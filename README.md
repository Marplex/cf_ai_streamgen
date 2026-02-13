# StreamGen

StreamGen is an AI Clipper and AI Clip/VOD Editor for streamers. It's not open source, but it is available here: https://streamgen.cc

Built by Marco Cimolai entirely on Cloudflare services. 100% serverless.

## Cloudflare Pages
- Frontend
  - React Router v7
  - Web-based video editor with AI captions, automatic face recognition, and AI title hooks

## Cloudflare Workers
- Backend for frontend API
- Processing microservices
  - Thumbnail
    - Convert MP4 first frame to JPG
    - Using WASM LibAV-H264 decoder and MozJPEG encoder
  - Transmuxer
    - Remuxes HLS streams into fMP4
  - AI Clipper
    - Finds highlights in HLS streams with Gemini
  - Indexer
    - Builds vector databases for VOD clip search
    - Flat binary vectors, hamming distance, R2 backed, 100% serverless.

## Workflows
- AI VOD Editor
  - Edits VODs into OTIO/FCPX timelines
  - Structured flow for AI-driven editing

## R2
- Storage for media assets
- Storage for flat binary vector databases

## Containers
- Converting long MP4 files to HLS streams
  - R2 mounted storage

## Durable Objects
- Scheduling posts for social media upload

## Queues
- Job queue for AI Clipping, VOD Editing and more...

## D1
- Main database for the app

---

**Proof of ownership**
```bash
dig streamgen.cc txt
```
