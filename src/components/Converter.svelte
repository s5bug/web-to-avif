<script module lang="ts">
import LibAV from 'libav.js/from-browser-to-avif'
import { onMount, untrack } from 'svelte'
import libavFactoryUrl from '../../node_modules/libav.js/dist/libav-6.9.8.1-from-browser-to-avif.wasm.mjs?url'
import libavWasmUrl from '../../node_modules/libav.js/dist/libav-6.9.8.1-from-browser-to-avif.wasm.wasm?url'
import { AVCodecID } from '../lib/ffmpeg_codec_ids.ts'

let libav: Promise<LibAV.LibAV>
if (import.meta.env.SSR) {
  libav = new Promise(() => {})
} else {
  libav = LibAV.LibAV({
    noworker: false,
    nothreads: true,
    yesthreads: false,
    toImport: libavFactoryUrl,
    wasmurl: libavWasmUrl,
  })
}

const avcodecToWebcodec = (avcodec: number): string => {
  switch (avcodec) {
    case AVCodecID.AV_CODEC_ID_H264:
      return 'avc1.4d401e'
    case AVCodecID.AV_CODEC_ID_HEVC:
      return 'hev1.1.6.L93.B0'
    case AVCodecID.AV_CODEC_ID_VP8:
      return 'vp8'
    case AVCodecID.AV_CODEC_ID_VP9:
      return 'vp09.00.10.08'
    case AVCodecID.AV_CODEC_ID_AV1:
      return 'av01.0.04M.08'
    default:
      throw new Error(
        `don't know how to turn ${avcodec} (${AVCodecID[avcodec]}) into webcodec`,
      )
  }
}

interface DemuxCtx {
  fmt_ctx: number
  videoStream: LibAV.Stream
  videoStreamIdx: number
}

const setupDemuxer = async (
  av: LibAV.LibAV,
  bytes: Uint8Array,
): Promise<DemuxCtx> => {
  await av.writeFile('in.vid', bytes)

  // 2: create demuxer for input
  const [fmt_ctx, streams] = await av.ff_init_demuxer_file('in.vid')
  // find first video stream
  let videoStreamIdx: number = -1
  let videoStream: LibAV.Stream | null = null
  for (let i = 0; i < streams.length; i++) {
    if (streams[i].codec_type === av.AVMEDIA_TYPE_VIDEO) {
      videoStreamIdx = i
      videoStream = streams[i]
      break
    }
  }
  if (videoStream === null) throw new Error('unable to find video stream')

  return { fmt_ctx, videoStream, videoStreamIdx }
}

interface VideoInfo {
  codec_id: number
  width: number
  height: number

  framerate_num: number
  framerate_den: number

  extradata?: Uint8Array
}

const readVideoInfo = async (
  av: LibAV.LibAV,
  ctx: DemuxCtx,
): Promise<VideoInfo> => {
  const codecpar_ptr = ctx.videoStream.codecpar

  const codec_id = await av.AVCodecParameters_codec_id(codecpar_ptr)
  const width = await av.AVCodecParameters_width(codecpar_ptr)
  const height = await av.AVCodecParameters_height(codecpar_ptr)
  const framerate_num = await av.AVCodecParameters_framerate_num(codecpar_ptr)
  const framerate_den = await av.AVCodecParameters_framerate_den(codecpar_ptr)
  const extradata_ptr = await av.AVCodecParameters_extradata(codecpar_ptr)
  const extradata_size = await av.AVCodecParameters_extradata_size(codecpar_ptr)

  let result: VideoInfo = {
    codec_id,
    width,
    height,
    framerate_num,
    framerate_den,
  }
  if (extradata_ptr !== 0 && extradata_size > 0) {
    result.extradata = await av.copyout_u8(extradata_ptr, extradata_size)
  }
  return result
}

interface EncodeCtx {
  c_ctx: number
  frame_ptr: number
  pkt_ptr: number
  fmt_ctx: number
  io_ctx: number
}

const setupEncoder = async (
  av: LibAV.LibAV,
  width: number,
  height: number,
): Promise<EncodeCtx> => {
  const [_codec, c_ctx, frame_ptr, pkt_ptr, _frame_size] =
    await av.ff_init_encoder('libaom-av1', {
      ctx: {
        width,
        height,
        pix_fmt: av.AV_PIX_FMT_YUV420P,
      },
      // 1 tick = 1 microsecond
      time_base: [1, 1000000],
      options: {
        'cpu-used': '4',
        // 'row-mt': '1',
        crf: '40',
        flags: '+global_header',
      },
    })

  const [fmt_ctx, _out_fmt, io_ctx, _streams] = await av.ff_init_muxer(
    { format_name: 'avif', filename: 'out.avif', open: true },
    // the stream operates in microseconds
    [[c_ctx, 1, 1000000]],
  )

  const writeHeaderRet = await av.avformat_write_header(fmt_ctx, 0)
  if (writeHeaderRet < 0)
    throw new Error(`avformat_write_header failed (${writeHeaderRet})`)

  return { c_ctx, frame_ptr, pkt_ptr, fmt_ctx, io_ctx }
}

const encodeFrame = async (
  av: LibAV.LibAV,
  videoFrame: VideoFrame,
  avCtx: EncodeCtx,
) => {
  const { c_ctx, frame_ptr, pkt_ptr, fmt_ctx, io_ctx } = avCtx

  if (videoFrame.format !== 'I420') {
    console.warn(`the ${videoFrame.format} peg goes in the I420 hole`)
  }

  const visibleRect = videoFrame.visibleRect
  if (visibleRect === null)
    throw new Error(`malformed video? visibleRect was null`)
  const exactWidth = visibleRect.width
  const exactHeight = visibleRect.height

  const copyOptions: VideoFrameCopyToOptions = { rect: visibleRect }
  const allocationSize = videoFrame.allocationSize(copyOptions)
  const rawBuffer = new Uint8Array(allocationSize)
  await videoFrame.copyTo(rawBuffer, copyOptions)
  videoFrame.close()

  const frame: LibAV.Frame = {
    data: rawBuffer,
    format: av.AV_PIX_FMT_YUV420P,
    width: exactWidth,
    height: exactHeight,
    // this timestamp is in microseconds so it lines up with the encoder timeline
    pts: videoFrame.timestamp,
    ptshi: 0,
  }

  const packets = await av.ff_encode_multi(
    c_ctx,
    frame_ptr,
    pkt_ptr,
    [frame],
    false,
  )

  if (packets.length > 0) {
    await av.ff_write_multi(fmt_ctx, pkt_ptr, packets)
  }
}

const flushAndExtract = async (
  av: LibAV.LibAV,
  avCtx: EncodeCtx,
): Promise<Uint8Array<ArrayBuffer>> => {
  const { c_ctx, frame_ptr, pkt_ptr, fmt_ctx, io_ctx } = avCtx

  const flushPackets = await av.ff_encode_multi(
    c_ctx,
    frame_ptr,
    pkt_ptr,
    [],
    true,
  )
  if (flushPackets.length > 0) {
    await av.ff_write_multi(fmt_ctx, pkt_ptr, flushPackets)
  }

  const writeTrailerRet = await av.av_write_trailer(fmt_ctx)
  if (writeTrailerRet < 0)
    throw new Error(`av_write_trailer failed (${writeTrailerRet})`)

  await av.ff_free_muxer(fmt_ctx, io_ctx)
  await av.ff_free_encoder(c_ctx, frame_ptr, pkt_ptr)

  const avifData = await av.readFile('out.avif')

  await av.unlink('in.vid')
  await av.unlink('out.avif')

  return avifData as Uint8Array<ArrayBuffer>
}

const demuxIntoDecoder = async (
  av: LibAV.LibAV,
  demuxCtx: DemuxCtx,
  videoInfo: VideoInfo,
  decoder: VideoDecoder,
): Promise<void> => {
  const demux_pkt_ptr = await av.av_packet_alloc()

  // default to 30fps
  let lastKnownDurationUs = 33333
  if (videoInfo.framerate_num > 0 && videoInfo.framerate_den > 0) {
    lastKnownDurationUs = Math.round(
      // microseconds from fraction
      (videoInfo.framerate_den / videoInfo.framerate_num) * 1000000,
    )
  }

  let previousPtsUs = 0

  while (true) {
    const [res, streamPackets] = await av.ff_read_frame_multi(
      demuxCtx.fmt_ctx,
      demux_pkt_ptr,
      {
        // 1MiB
        limit: 1048576,
      },
    )

    const videoPackets = streamPackets[demuxCtx.videoStreamIdx]

    for (const pkt of videoPackets) {
      const tb_num = demuxCtx.videoStream.time_base_num
      const tb_den = demuxCtx.videoStream.time_base_den

      let durationUs: number
      if (pkt.duration !== undefined && pkt.duration > 0) {
        durationUs = Math.round((pkt.duration * tb_num * 1000000) / tb_den)
        lastKnownDurationUs = durationUs
      } else {
        durationUs = lastKnownDurationUs
      }

      let ptsUs: number
      if (pkt.pts !== undefined) {
        ptsUs = Math.round((pkt.pts * tb_num * 1000000) / tb_den)
      } else {
        ptsUs = previousPtsUs + durationUs
      }

      previousPtsUs = ptsUs

      decoder.decode(
        new EncodedVideoChunk({
          type: (pkt.flags || 0) & av.AV_PKT_FLAG_KEY ? 'key' : 'delta',
          timestamp: ptsUs,
          duration: durationUs,
          data: pkt.data,
        }),
      )
    }

    if (res === av.AVERROR_EOF) {
      break
    }
  }

  await av.av_packet_free(demux_pkt_ptr)
}

let files: FileList | null = $state(null)
let hasFile: boolean = $derived.by(() => files !== null && files.length === 1)

let startTime: Temporal.Instant | null = $state(null)
let elapsed: Temporal.Duration | null = $state(null)
let currentFrame: number = $state(0)
let totalFrames: number = $state(0)

let resultArray: Uint8Array<ArrayBuffer> | null = $state(null)
let resultUrl: string | null = $derived.by(() => {
  if (resultArray !== null) {
    const blob = new Blob([resultArray], { type: 'image/avif' })
    return URL.createObjectURL(blob)
  } else return null
})

const convertFile = async () => {
  if (files !== null && startTime === null) {
    resultArray = null

    startTime = Temporal.Now.instant()
    currentFrame = 0
    totalFrames = 0

    const file = files[0]

    const av = await libav

    const uploadBytes = await file.bytes()
    const demuxCtx = await setupDemuxer(av, uploadBytes)

    const videoInfo = await readVideoInfo(av, demuxCtx)

    const encodeCtx = await setupEncoder(av, videoInfo.width, videoInfo.height)

    let frameEncodingQueue: Promise<void> = Promise.resolve()

    const decoder = new VideoDecoder({
      output: (frame) => {
        totalFrames++

        frameEncodingQueue = frameEncodingQueue.then(async () => {
          await encodeFrame(av, frame, encodeCtx)
          currentFrame++
        })
      },
      error: (e) => console.error('video decoder error', e),
    })

    decoder.configure({
      codec: avcodecToWebcodec(videoInfo.codec_id),
      codedWidth: videoInfo.width,
      codedHeight: videoInfo.height,
      description: videoInfo.extradata,
      // we want to force I420
      hardwareAcceleration: 'prefer-software',
    })

    await demuxIntoDecoder(av, demuxCtx, videoInfo, decoder)

    await decoder.flush()
    await frameEncodingQueue
    resultArray = await flushAndExtract(av, encodeCtx)

    startTime = null
  }
}
</script>

<script lang="ts">
onMount(() => {
  $effect(() => {
    const timeNow = startTime
    if (timeNow !== null) {
      let keepGoing = true

      untrack(() => {
        const updateElapsed = () => {
          elapsed = Temporal.Now.instant().since(timeNow)
          if (keepGoing) requestAnimationFrame(updateElapsed)
        }
        requestAnimationFrame(updateElapsed)
      })

      return () => {
        keepGoing = false
      }
    }
  })
})

let estimatedTotalTime: Temporal.Duration | null = $derived.by(() => {
  if (elapsed === null || totalFrames === 0 || currentFrame === 0) return null

  const progress = currentFrame / totalFrames
  const elapsedAsMilliseconds = elapsed.total({ unit: 'milliseconds' })
  const divideByProgress = elapsedAsMilliseconds / progress

  return Temporal.Duration.from({ milliseconds: Math.round(divideByProgress) })
})

let estimatedTimeRemaining: Temporal.Duration | null = $derived.by(() => {
  if (elapsed === null || estimatedTotalTime === null) return null

  return estimatedTotalTime.subtract(elapsed)
})

const formatter = new Intl.DurationFormat('en-US', {
  style: 'long',
})
</script>

<div>
  <input type="file" bind:files>
  <button
    type="button"
    disabled={!hasFile && startTime === null}
    onclick={convertFile}
  >
    Convert
  </button>
</div>

{#if startTime !== null}
  <div>
    {currentFrame}/{totalFrames}
    <progress max={totalFrames} value={currentFrame}></progress>
    {#if elapsed !== null}
      <ul>
        <li>Elapsed: {formatter.format(elapsed.round('seconds'))}</li>
        {#if estimatedTotalTime !== null}
          <li>
            Estimated Total Time:
            {formatter.format(estimatedTotalTime.round('seconds'))}
          </li>
        {/if}
        {#if estimatedTimeRemaining !== null}
          <li>
            Estimated Time Remaining:
            {formatter.format(estimatedTimeRemaining.round('seconds'))}
            {#if currentFrame === totalFrames}
              (it's probably doing a final compression pass, not actually stuck)
            {/if}
          </li>
        {/if}
      </ul>
    {/if}
  </div>
{/if}

{#if resultUrl !== null}
  <img alt="AVIF conversion of user input" src={resultUrl}>
{/if}
