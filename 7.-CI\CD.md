Endpoint testing is performed with Pytest at each change detected in a pull request on the main branch

![image](https://user-images.githubusercontent.com/50910146/154803679-ccc64906-156c-47e9-815f-7151396656ae.png)

Code checking is performed with Lint at each change detected in a pull request on the main branch

![image](https://user-images.githubusercontent.com/50910146/154803702-0498d557-2426-4bd8-9a09-f1eda17376de.png)

The Backend Docker image and Frontend Docker image are automatically built, published and deployed on the Google Cloud Platform, each time a pull request is merged into the main branch.