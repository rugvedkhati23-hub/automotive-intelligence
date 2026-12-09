# Global Automotive Intelligence

Independent automotive research portfolio inspired by product intelligence work at Valeo. Developed with AI assistance.

## Deployment

1. Configure OpenAI API billing and create a fresh key. Store it as a repository Actions secret named OPENAI_API_KEY. Never commit it.
2. In Settings → Pages select GitHub Actions.
3. Open Actions → Update automotive intelligence → Run workflow.
4. Check logs and visit the Pages URL after successful deployment.

## Methodology

Scheduled RSS and targeted news discovery feeds are sampled every six hours, duplicate URLs and identical headlines screened, metadata classified by OpenAI, and relevant records published to a searchable dashboard. The budget is 45 new candidates per run. GitHub may delay scheduled runs or disable them after inactivity. The platform starts empty. Source-region labels indicate query coverage, not confirmed vehicle availability. AI outputs are unreviewed research leads; verify original sources before decisions. Headlines and available official feed summaries are used, not full articles. Source terms should be reviewed before public redistribution. No confidential employer data is used. API charges are separate from ChatGPT subscriptions.

## Local test

Install requirements, set OPENAI_API_KEY securely in your environment, run python update.py, then python -m http.server 8000 --directory site. Live API and source availability require testing. No measured efficiency improvements are claimed.
