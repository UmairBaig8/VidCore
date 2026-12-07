# Contributing to VidCore

Fork the repository and create a focused branch. Use Python 3.10+ and FFmpeg; model-backed tests require a separately configured vLLM endpoint.

```bash
git clone https://github.com/UmairBaig8/VidCore.git
cd VidCore
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python main.py doctor
python tests.py --quick
```

For API smoke tests, install the test client dependency (httpx) if needed and run `python test_api.py`. Review printed failures; existing runners are being improved in [#1](https://github.com/UmairBaig8/VidCore/issues/1). Full video/model E2E testing is opt-in and requires a running inference service and authorized sample video.

Keep changes focused, document configuration changes, include regression tests and describe any model or GPU requirements in your pull request. Do not commit credentials, private videos, model weights or generated output. Report security issues using [SECURITY.md](SECURITY.md).
