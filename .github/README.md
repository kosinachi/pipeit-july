# PipeIt July CI/CD Project
![CI/CD](https://github.com/kosinachi/pipeit-july/actions/workflows/ci.yml/badge.svg)

## Project overview
This is a very small website built with Node.js and Express. It says hello, and it has two extra pages: one tells you if the app is healthy and the other tells you which version is running.

The app is simple on purpose, because the real project is the pipeline behind it. Each time I push to main, GitHub tests my code, packages it, puts it online, and then checks that the live site is running the same code it just tested. If a test fails, nothing goes live.

## Tools used
Node.js 22, Express, Git, GitHub Actions, Render.

## Run locally
'npm ci'
'npm start'
Then open http://localhost:3000 in a browser.

## Run tests
'npm test'

There are three tests. They check the add() function, the /health page and the /version page.t

## CI/CD pipeline
The pipeline is in .github/workflows/ci.yml. It runs when I push to main, when I open or update a pull request into main, or when I start it by hand from the Actions tab.

'Push to main:   test -> package -> deploy (and verify)'
P'ull request:   test -> package -> stop'
'Failed test:    test -> stop'
Test installs the app and runs the three tests.
Package puts the app in a ZIP file, which GitHub keeps for 14 days. Render doesn't use this ZIP. It builds from my commit instead, so the ZIP is a record of what passed.
Deploy asks Render to publish the exact commit that was tested. It then keeps checking /version until the live site shows that same commit, and finally checks that the pages open.
needs: is what keeps the jobs in order. Package needs test, and deploy needs both of them, so one failed test stops everything after it.

Deploy is skipped on pull requests because a pull request is only a suggestion. I want to know if the change works, but the public shouldn't see it until it has been merged.

## Live application
Live site: https://pipeit-july-smfu.onrender.com/

/health shows {"status":"ok"} when the app is running.
/version shows the ID of the commit that is live, so I can compare it with the one in GitHub Actions.
The site is on Render's free plan, so it goes to sleep when nobody is using it. The first visit can take about a minute.health and /version show]

## Security
Render gave me a deploy hook, which is a private link that can publish my site. Anyone who has it could trigger a deployment, so I treat it like a password. It is saved in GitHub Secrets, and the workflow only uses its name, RENDER_DEPLOY_HOOK_URL. The real link is not in my code because this repository is public, and deleting it later would not remove it from the Git history.

My site's address is saved as a normal variable because it is public anyway. The workflow only has permission to read my code, and I turned off Render's auto-deploy so that code can't go live without passing the tests.

## Troubleshooting log
What broke: I broke a test on purpose to see if the pipeline would stop it. On a separate branch called feature/failing-test, I changed the expected answer for add(2, 3) from 5 to 99 and opened a pull request.

How I found it: The first attempt of the run: The install and test went red, and package application and deploy were skipped. Failed run: https://github.com/kosinachi/pipeit-july/actions/runs/52560108043/job/162624969559?pr=2

How I fixed it: I changed 99 back to 5, committed it as "Fix and test" and pushed again. After the MERGE, the checks were green, and the deployment worked


## Reflection
Why does each job do its own checkout instead of sharing files with the previous job?

Each job runs on its own fresh computer, and that computer is thrown away when the job ends. So when package starts, the files from the test job aren't there. It has to get its own copy of the code. It is a bit of repeated work, but it means every job starts clean and nothing left over from an earlier job can affect the result. Both jobs check out the same commit, so they are still working on the same code. If I really needed to pass a file from one job to another, I would upload it as an artefact and download it in the next job.

What would you add to this pipeline next, and why?

I would add branch protection on main. Right now the pipeline stops broken code from going live, but it doesn't stop someone from merging it. If that happened, main would be broken and nothing new could be deployed until it was fixed. With branch protection, GitHub would not allow the merge until the tests pass, so the problem would be caught earlier.