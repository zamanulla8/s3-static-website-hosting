# Static Website Hosting on Amazon S3

## Project Overview
This project demonstrates the deployment and hosting of a **static website** using **Amazon S3**. The website is fully static, containing only HTML, CSS, JavaScript, and other assets without any server-side processing. Amazon S3 provides a scalable, secure, and cost-effective solution for hosting static websites.

## Features
- Fully static website hosted on **Amazon S3**
- Customizable HTML, CSS, and JS files
- Publicly accessible via a generated S3 website URL
- Cost-efficient and scalable hosting solution

## Prerequisites
Before deploying, ensure you have:
- An **AWS account**
- AWS CLI installed and configured (optional for deployment via CLI)
- A prepared static website folder with `index.html` and optional assets (CSS, JS, images)

## Deployment Steps

### 1. Create an S3 Bucket
- Go to the **Amazon S3 console**
- Click **Create bucket**
- Enter a unique bucket name
- Select a region
- Uncheck **Block all public access** (to allow website access)
- Create the bucket

### 2. Upload Website Files
- Open the newly created bucket
- Click **Upload** and add your static website files
- Ensure `index.html` is present

### 3. Configure Bucket for Website Hosting
- Go to **Properties → Static website hosting**
- Enable **Use this bucket to host a website**
- Set **Index document** as `index.html`
- (Optional) Set **Error document** as `error.html`

### 4. Set Bucket Policy for Public Access
To make the website publicly accessible, add the following bucket policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*"
        }
    ]
}
