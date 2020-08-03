Using CDN (CloudFront) is going to definitely accelerate the delivery of files like Applications (Zip File). However, it should not be done at the loss of control. We would like to achieve content delivery acceleration while keeping control on who can access what.  

This document is gathering all the resources required to achieve this function.  


# 1. References

[AWS Signed URLs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-signed-urls.html)   
[Introduction of Lamdba@Edge](https://aws.amazon.com/blogs/aws/lambdaedge-intelligent-processing-of-http-requests-at-the-edge/)   
[Lamda Edge Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/lambda-generating-http-responses.html)   


# 2. Examples


Inline-style: 
![alt text](https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 1")  


![Peace](https://git.kaiostech.com/cloud/static-contents/blob/master/cdn-wiki/20180227_140142.png "Peace or war")  


# 3. Setup 

Use Cloud Distribution E1394WQMLW9O59 mapped to dgss3zp1bo4xb.cloudfront.net which point to origin storage.stage.kaiostech.com.  


Settings as follow:  

![General](https://git.kaiostech.com/cloud/static-contents/blob/master/cdn-wiki/20190124_144505.png "General")  

![Origins](https://git.kaiostech.com/cloud/static-contents/blob/master/cdn-wiki/20190124_144512.png "Origins")  

![Behaviors](https://git.kaiostech.com/cloud/static-contents/blob/master/cdn-wiki/20190124_144521.png "Behaviors")  

![Behaviors2](https://git.kaiostech.com/cloud/static-contents/blob/master/cdn-wiki/20190124_144526.png "Behaviors2")  



Lambda Function Associations:

Viewer Request:   arn:aws:lambda:us-east-1:148493823448:function:kaicloud_creds_check:33   

Origin Request:   arn:aws:lambda:us-east-1:148493823448:function:origin_forward_request:17  



