* Endpoint testing is performed with Pytest at each change detected in a pull request on the main branch.

  ![image](https://user-images.githubusercontent.com/50910146/154803679-ccc64906-156c-47e9-815f-7151396656ae.png)

* Code checking is performed with Lint at each change detected in a pull request on the main branch.

  ![image](https://user-images.githubusercontent.com/50910146/154803759-d62359fd-9e81-4ea3-8bb9-47c5e4a6474d.png)


* The Backend Docker image and Frontend Docker image are automatically built, published and deployed on the Google Cloud Platform, each time a pull request is merged into the main branch.

* The workflows are available here: [Workflows](https://github.com/se4ai2122-cs-uniba/Volcanic-eruption-prediction/tree/main/.github/workflows)