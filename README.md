# Global Automotive Intelligence

Independent automotive research portfolio inspired by product intelligence work at Valeo. Developed with AI assistance.

## Deployment

1. In Settings → Pages select GitHub Actions.
2. Open Actions → Update automotive intelligence → Run workflow.
3. Check logs and visit the Pages URL after successful deployment.

No paid API or API key is required. The workflow runs Qwen 2.5 1.5B locally via Ollama on a standard public-repository GitHub-hosted runner.

## Methodology

Scheduled RSS and targeted news discovery feeds are sampled every six hours, duplicate URLs and identical headlines screened, metadata classified by the local Qwen model, and relevant records published to a searchable dashboard. The budget is 24 new candidates per run. GitHub may delay scheduled runs or disable them after inactivity. The platform starts empty. Source-region labels indicate query coverage, not confirmed vehicle availability. AI outputs are unreviewed research leads; verify original sources before decisions. Headlines and available official feed summaries are used, not full articles. Source terms should be reviewed before public redistribution. No confidential employer data is used. No paid inference service is called. The smaller model may misclassify signals and requires validation.

## Local test

Install requirements and Ollama, start the Ollama service and run ollama pull qwen2.5:1.5b, then run python update.py, then python -m http.server 8000 --directory site. Live model inference and source availability require testing. No measured efficiency improvements are claimed.
