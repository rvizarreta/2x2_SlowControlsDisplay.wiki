GitHub self-hosted runners are computing resources that you set up and manage on your own infrastructure. These runners are used in conjunction with GitHub Actions, a continuous integration and continuous deployment (CI/CD) service provided by GitHub.

GitHub Actions is a platform that allows you to automate workflows in your GitHub repositories. These workflows consist of a series of steps that can be triggered by various events, such as code pushes, pull requests, or issue creation. GitHub Actions provide a way to streamline and automate your software development processes.

When you define a workflow in GitHub Actions, the actual execution of the workflow steps requires computing resources. GitHub provides virtual environments for this purpose, but sometimes you may need specific configurations or dependencies that are not available in the default environments.

To address the need for custom environments, GitHub allows you to use self-hosted runners. These are machines that you set up and maintain in your own infrastructure, such as your local servers or cloud instances. Instead of using GitHub's hosted virtual environments, your workflows can run on these self-hosted runners, giving you more control over the execution environment.

To add your first runner, go to your repository (assuming a repository-level runner) and then go to settings/Actions/Runners and create it following the instructions.

To start the runner go to the folder `/actions-runner` and run:

```bash
./run.sh
```

To run a job in this runner, add this to your YAML file:
```bash
runs-on: self-hosted
```