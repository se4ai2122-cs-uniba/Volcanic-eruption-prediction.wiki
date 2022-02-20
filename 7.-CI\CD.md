# CI
When is created a pull request to the main branch the [Lint and Test workflows](https://github.com/se4ai2122-cs-uniba/Volcanic-eruption-prediction/tree/main/.github/workflows) are triggered.   
* The first analyzes the code quality with Pylint.  

![image](https://user-images.githubusercontent.com/50910146/154803759-d62359fd-9e81-4ea3-8bb9-47c5e4a6474d.png) 

* The second perform the test of the training, evaluation and api scripts, moreover generate a [code coverage report](https://app.codecov.io/gh/se4ai2122-cs-uniba/Volcanic-eruption-prediction).  

![image](https://user-images.githubusercontent.com/50910146/154803679-ccc64906-156c-47e9-815f-7151396656ae.png)
![image](https://user-images.githubusercontent.com/50910146/154807213-5b01b0ec-22d5-433e-b725-ec66e7a7d7e4.png)
![image](https://user-images.githubusercontent.com/50910146/154807100-37daa234-ba17-4f23-bc67-abd0960f2c5c.png)

# CD
We have chosen to deploy our system on Google Cloud Platform because it offer a 90 days free trial and 300 free credits usable with many Google Cloud products.  
   
On pushes with a specific comment on the main branch, the [deployement workflow](https://github.com/se4ai2122-cs-uniba/Volcanic-eruption-prediction/blob/main/.github/workflows/deployment.yml) is triggered. It automatically build, using [Google Cloud Build](https://cloud.google.com/build) , the backend and/or frontend Docker images, push them on [Google Container Registry](https://cloud.google.com/container-registry) and deploy them on [Google Cloud Run](https://cloud.google.com/run) which allow to deploy highly scalable containerized applications on a fully managed serverless platform, automatically scaling container instances from zero to N depending on traffic.

A monitoring dashboard is provided for each deployed container:
  
![image](https://user-images.githubusercontent.com/57794060/154849570-257f0759-4323-4b35-a00d-b67a1cfe5d72.png)

