# ScreenVeil API quickstart

Send a file with your Gumroad license key in the `X-API-Key` header:

```bash
curl -s -X POST https://promptuai-screenveil-api.hf.space/analyze \
  -H "X-API-Key: $SCREENVEIL_LICENSE_KEY" \
  -F "file=@invoice.pdf"
```

Official site: https://teampromptuai-dev.github.io
