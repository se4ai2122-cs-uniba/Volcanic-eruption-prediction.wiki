Endpoint testing is performed with Pytest at each change detected in a pull request on the main branch

![image](https://user-images.githubusercontent.com/50910146/154803471-c7b2b32c-7c77-4d1d-bf54-6ad244bd4d45.png)

Code checking is performed with Lint at each change detected in a pull request on the main branch

![image](https://user-images.githubusercontent.com/50910146/154803492-262cbd81-9e0a-4ced-b7e5-43ce0451f866.png)

The Backend Docker image and Frontend Docker image are automatically built, published and deployed on the Google Cloud Platform, each time a pull request is merged into the main branch.