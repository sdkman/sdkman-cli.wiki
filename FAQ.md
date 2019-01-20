### I'm located in Russia and SDKMAN always reports that the Internet is not available. Is the service down?

Unfortunately the Russian authorities have blocked all access to [Digital Ocean](https://www.digitalocean.com/), the cloud platform where our services are hosted. If you are having this issue and find yourself in Russia, we recommend that you use a VPN or proxy in order to use SDKMAN on your machine.

### I'm not seeing version XXX of my favourite SDK on SDKMAN. What can I do?

Adding a new Version to an existing Candidate on SDKMAN is as simple as raising a pull request on our [Database Migrations project](https://github.com/sdkman/sdkman-db-migrations). When the PR has been reviewed, approved and merged it will be run against our database making it available for all our users.