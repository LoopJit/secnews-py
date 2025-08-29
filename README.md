# secnews-py

**Python api client** for security readers.

## What is it?

Readers asked for hands-on tools mentioned in our coverage. It embeds the face search widget and ai and deepfake detector widget.

## How do I use it?

- `pip install -e .`
- Set `HOSTED_SEARCH_URL` and `HOSTED_API_KEY` from the provider's API docs.

```bash
python -c "from secnews_py.client import HostedClient, normalise; print(normalise(HostedClient().search('me.jpg')))"
```

## Where does my referral code go?

Wherever `YOURCODE` appears. The snippet is:

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## How does it work in this stack?

A thin `requests` client for a face-search or OSINT API: rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. I do not hard-code endpoints or response fields; set them from the provider's API docs.

## Anything that can go wrong?

- Read the provider's terms and rate limits before you automate anything.
- Only search with photos you have the right to use.

## Is it okay to run searches on anyone?

No. Use responsibly and read the terms. Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

## Is there more?

Hosted option: FaceSeek has a developer API, documented at https://www.faceseek.online/resources#api.

## License

MIT
