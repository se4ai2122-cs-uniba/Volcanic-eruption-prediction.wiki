# CI
When is created a pull request to the main branch the [Lint and Test workflows](https://github.com/se4ai2122-cs-uniba/Volcanic-eruption-prediction/tree/main/.github/workflows) are triggered.   
* The first analyzes the code quality with Pylint.  

![image](https://user-images.githubusercontent.com/50910146/154803759-d62359fd-9e81-4ea3-8bb9-47c5e4a6474d.png) 

* The second perform the test of the training, evaluation and api scripts, moreover generate a [code coverage report](https://app.codecov.io/gh/se4ai2122-cs-uniba/Volcanic-eruption-prediction).  

![image](https://user-images.githubusercontent.com/50910146/154803679-ccc64906-156c-47e9-815f-7151396656ae.png)
![image](https://user-images.githubusercontent.com/50910146/154807213-5b01b0ec-22d5-433e-b725-ec66e7a7d7e4.png)
![image](https://user-images.githubusercontent.com/50910146/154807100-37daa234-ba17-4f23-bc67-abd0960f2c5c.png)

# CD
* The Backend Docker image and Frontend Docker image are automatically built, published and deployed on the Google Cloud Platform, each time a pull request is merged into the main branch.
