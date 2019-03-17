There are several great tools to help make better use of GitHub:

- [https://github.com/richsalz/ietf-gh-scripts](https://github.com/richsalz/ietf-gh-scripts)
- [https://github.com/dontcallmedom/github-notify-ml](https://github.com/dontcallmedom/github-notify-ml)
- [https://github.com/martinthomson/i-d-template](https://github.com/martinthomson/i-d-template)

Below is a list of possible extensions to these tools to improve the GitHub experience for WG participants:

- An app that helps users track unreviewed PRs across different GitHub draft repositories, as well as their status with respect to draft editor copies.
- A post-commit hook that will transform PR commit messages into draft change log contents.
- A tool that will ensure TODOs which require consensus reference corresponding issue numbers in the repository.
- A wrapper script around [https://github.com/martinthomson/i-d-template/](https://github.com/martinthomson/i-d-template/) for initializing repositories. This script might prompt users for the draft name and some other
basic details, and then create the resulting markdown files and configure the repository.
- A tool that takes issue or PR numbers and generates draft emails for the list when consensus is needed. In other words, a quick way to take discussion from GitHub to a WG list.
- Tooling to archive mailing list discussions in a repo for posterity.