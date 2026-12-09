# Global Automotive Intelligence

Independent automotive research portfolio inspired by product intelligence work at Valeo. Developed with AI assistance.

## Deployment

1. In Settings → Pages select GitHub Actions.
2. Open Actions → Update automotive intelligence → Run workflow (main).
3. Check logs and visit the Pages URL after successful deployment.

No paid API or API key is required. Qwen 2.5 1.5B runs via Ollama on a standard public-repository GitHub-hosted runner.

## Coverage and historical archive

The source directory contains 277 configured target entries, grouped into 78 monitoring channels including direct feeds and targeted search discovery. Coverage includes global OEMs, system and component suppliers, lighting, optics, semiconductors, materials, batteries, software, sensing, engineering, industry publications (including public DVN), research and regulatory bodies. Supplier tiers vary by customer and programme; business segment labels are not fixed tiers.

Every six hours the workflow samples the original channels and DVN, rotates 12 additional channels and attempts 10 historical source/year windows, newest first, targeting 2010 onwards. Historical windows are search queries, not complete archives. Search results can be incomplete, unavailable or misdated; the initial sweep will take many runs. The dashboard retains collected public headlines, publication metadata and source links instead of truncating to the latest 1,500 records. It indexes collected records immediately, with a separate queue for up to 24 AI classifications per run. Records not yet classified remain searchable and explicitly marked Pending AI; the queue can grow faster than inference capacity. Duplicate URLs and exact normalized headlines are screened. Low-relevance records are retained and labelled. The current single JSON store will eventually need partitioning if it becomes large.

The dashboard supports year, publisher, technology, source segment, region and AI processing-state filters plus a searchable source directory. Use external public news search for missing or older records. Coverage region is a source query label, not a confirmed vehicle market. No claim is made to complete historical or worldwide coverage. The configured domains and live feed accessibility require validation. Only public metadata is indexed; no subscriber-only reports, private employer data or paywall bypassing. Follow source terms and verify claims against original publications. AI outputs are research leads, not verified facts. No paid inference service is called, and no efficiency results are claimed.

## Local test

Install requirements and Ollama, start the Ollama service, run `ollama pull qwen2.5:1.5b`, then `python update.py` and `python -m http.server 8000 --directory site`. GitHub may delay scheduled runs or disable them after inactivity.
