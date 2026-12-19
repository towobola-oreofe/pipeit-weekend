
PipeIt Weekend: My CI/CD Pipeline

Live Site: View My Live Site

A CI/CD pipeline I built with GitHub Actions during PipeIt Weekend by SKILL.SCH.

Every change I push is automatically tested, a web page is built using my own custom GitHub Action, and the result is published to GitHub Pages.

The pipeline also rebuilds itself every morning on a scheduled basis.

How It Works

The pipeline is triggered by:

A push to the main branch.
A daily scheduled run.
Manually clicking the Run workflow button.
Pipeline Flow
Test → Runs bash tests/check.sh to check for issues. If something is wrong, the pipeline fails.
Build → Uses my custom GitHub Action (.github/actions/build-card) to generate site/index.html.
Deploy → Automatically publishes the generated site to GitHub Pages.
What's in This Repository?
File	Description
.github/workflows/hello.yml	My first workflow: prints a message on every push.
.github/workflows/ci.yml	Runs my test on every push and pull request.
.github/workflows/pipeline.yml	Runs the test, builds the site with my custom action, and deploys it to GitHub Pages.
.github/actions/build-card/action.yml	My custom action that builds the status page.
tests/check.sh	My test script that checks whether this README contains a title.
My Custom GitHub Action: build-card

build-card is a composite GitHub Action that I created to automate the generation of my status page.

It accepts two inputs:

name (required): The name displayed on the generated page.
message (optional): A custom message displayed on the page.

The action:

Generates site/index.html.
Displays the workflow run number, commit, and time.
Adds a summary to the GitHub Actions run page.
Example Usage
yaml
- uses: ./.github/actions/build-card
  with:
    name: Your Name
    message: Built automatically by my own GitHub Action

What I Learned

During PipeIt Weekend, I learned:

How GitHub Actions workflows work and how to organise them inside .github/workflows.
How to use workflow triggers such as push, pull_request, schedule, and workflow_dispatch.
How the needs: keyword controls job execution order, ensuring that a failed test prevents a broken site from going live.
How to create and reuse my own custom GitHub Action with inputs and outputs.
How to inspect failed workflow logs, identify issues, and fix them.
What I Would Add Next

Here are some improvements I plan to make:

Run checks on pull requests and protect the main branch.
Add a second test to improve pipeline coverage.
Publish my custom GitHub Action so other repositories can use it.
About

Built by: Towobola Oreofe

Event: PipeIt Weekend by SKILL.SCH

Project: CI/CD Pipeline with GitHub Actions

Live Project: https://towobola-oreofe.github.io/pipeit-weekend/
