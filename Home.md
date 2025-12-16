Welcome to the workers-for-platforms-example wiki!
2025-11-11T16:49:30.6441513Z Current runner version: '2.329.0'
2025-11-11T16:49:30.6473604Z ##[group]Runner Image Provisioner
2025-11-11T16:49:30.6474829Z Hosted Compute Agent
2025-11-11T16:49:30.6475606Z Version: 20251016.436
2025-11-11T16:49:30.6476600Z Commit: 8ab8ac8bfd662a3739dab9fe09456aba92132568
2025-11-11T16:49:30.6478098Z Build Date: 2025-10-15T20:44:12Z
2025-11-11T16:49:30.6478960Z ##[endgroup]
2025-11-11T16:49:30.6479789Z ##[group]Operating System
2025-11-11T16:49:30.6480765Z Ubuntu
2025-11-11T16:49:30.6481490Z 24.04.3
2025-11-11T16:49:30.6482158Z LTS
2025-11-11T16:49:30.6483091Z ##[endgroup]
2025-11-11T16:49:30.6483858Z ##[group]Runner Image
2025-11-11T16:49:30.6484698Z Image: ubuntu-24.04
2025-11-11T16:49:30.6485569Z Version: 20251102.99.1
2025-11-11T16:49:30.6487674Z Included Software: https://github.com/actions/runner-images/blob/ubuntu24/20251102.99/images/ubuntu/Ubuntu2404-Readme.md
2025-11-11T16:49:30.6490482Z Image Release: https://github.com/actions/runner-images/releases/tag/ubuntu24%2F20251102.99
2025-11-11T16:49:30.6492059Z ##[endgroup]
2025-11-11T16:49:30.6493875Z ##[group]GITHUB_TOKEN Permissions
2025-11-11T16:49:30.6496326Z Contents: read
2025-11-11T16:49:30.6497584Z Metadata: read
2025-11-11T16:49:30.6498523Z Pages: write
2025-11-11T16:49:30.6499275Z ##[endgroup]
2025-11-11T16:49:30.6502166Z Secret source: Actions
2025-11-11T16:49:30.6503311Z Prepare workflow directory
2025-11-11T16:49:30.6965930Z Prepare all required actions
2025-11-11T16:49:30.7024731Z Getting action download info
2025-11-11T16:49:30.9551973Z Download action repository 'actions/deploy-pages@v4' (SHA:d6db90164ac5ed86f2b6aed7e0febac5b3c0c03e)
2025-11-11T16:49:31.5889352Z Complete job name: deploy
2025-11-11T16:49:31.6663178Z ##[group]Run actions/deploy-pages@v4
2025-11-11T16:49:31.6664269Z with:
2025-11-11T16:49:31.6664905Z   token: ***
2025-11-11T16:49:31.6665313Z   timeout: 600000
2025-11-11T16:49:31.6665736Z   error_count: 10
2025-11-11T16:49:31.6666162Z   reporting_interval: 5000
2025-11-11T16:49:31.6666657Z   artifact_name: github-pages
2025-11-11T16:49:31.6668175Z   preview: false
2025-11-11T16:49:31.6668955Z ##[endgroup]
2025-11-11T16:49:31.9830446Z Fetching artifact metadata for "github-pages" in this workflow run
2025-11-11T16:49:32.0396481Z Found 1 artifact(s)
2025-11-11T16:49:32.0410271Z Creating Pages deployment with payload:
2025-11-11T16:49:32.0411209Z {
2025-11-11T16:49:32.0411666Z 	"artifact_id": 4534111835,
2025-11-11T16:49:32.0412390Z 	"pages_build_version": "b3638e568c190785977dae77208b9e4d0c6d64cc",
2025-11-11T16:49:32.0461339Z 	"oidc_token": "***"
2025-11-11T16:49:32.0461769Z }
2025-11-11T16:49:32.3263992Z Created deployment for b3638e568c190785977dae77208b9e4d0c6d64cc, ID: b3638e568c190785977dae77208b9e4d0c6d64cc
2025-11-11T16:49:37.3288563Z Getting Pages deployment status...
2025-11-11T16:49:37.4257546Z Reported success!
2025-11-11T16:49:37.4493169Z Evaluate and set environment url
2025-11-11T16:49:37.4498382Z Evaluated environment url: https://dianecloud.github.io/Dianecloud.glowing/
2025-11-11T16:49:37.4499669Z Cleaning up orphan processes[text](url)