This project can be executed directly from within the Jupyter notebooks for each stage of the project.  Due to the time required to train the model, it is recommended that a GPU is used.  Here are the steps to get running on AWS.   
Also note there is a number of YouTube videos that support this repo, which can be found [here](https://www.youtube.com/playlist?list=PLJtqqeC4KrwQos6A3uMbZloJgM54R0H12).

## Setting up AWS Environment
### Getting AWS Account
The very first step is creating an AWS account.  Please see the steps and video outlined in this [site](https://aws.amazon.com/premiumsupport/knowledge-center/create-and-activate-aws-account/).

### EC2 Instance Limits
When you first create an account there may be [EC2](https://aws.amazon.com/ec2/) instance limits.  To review and modify your limits, please go to this [site](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Limits).  Note that these limits are unique to the selected AWS [region](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.RegionsAndAvailabilityZones.html), which can be selected in the top right corner of the AWS console.  The `N. Virginia` region was used in this project but you may use another.   

Please see the SageMaker instance type pricing [here](https://aws.amazon.com/sagemaker/pricing/) and more details about the instances [here](https://aws.amazon.com/sagemaker/pricing/instance-types/).  Note that you can select different types for launching the notebook and then building the model.  For this project we will be using `ml.t2.medium` for the general notebook usage and `ml.p2.xlarge` for building the model. Note there is ~27 times difference in the pricing.

### Deploying a SageMaker Notebook Instance
All of the work in this project is accessed through [Jupyter Notebooks](https://jupyter.org/) running on SageMaker.  If you are new to Jupyter and would like to learn more, [here](https://www.dataquest.io/blog/jupyter-notebook-tutorial/) is a good tutorial.  

To deploy the notebook please view and follow the this [video](https://youtu.be/w2r8ffcBVSo).  Once you have followed this video, you should see the contents of this repo.
