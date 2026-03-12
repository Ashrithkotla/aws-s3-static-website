# AWS Static Website Hosting (S3 + CloudFront)

## Project Overview
This project demonstrates how to host a static website using Amazon S3 and distribute it globally using Amazon CloudFront.

The website is built using basic HTML and CSS and deployed on AWS cloud infrastructure.

## Architecture
User → CloudFront CDN → Amazon S3 Bucket → Static Website Files

CloudFront caches and distributes the website globally for faster access.

## Technologies Used
- Amazon S3 (Static Website Hosting)
- Amazon CloudFront (Content Delivery Network)
- HTML
- CSS
- GitHub (Version Control)

## Project Structure

aws-s3-static-website
│
├── index.html
├── style.css
├── error.html
└── README.md

## Steps Implemented

### 1. Create S3 Bucket
A new S3 bucket was created to store the website files.

Example bucket name:
my-travel-blog-ashrith

### 2. Upload Website Files
The following files were uploaded:

- index.html
- style.css
- error.html

### 3. Enable Static Website Hosting
Static hosting was enabled in the bucket properties.

Index document:
index.html

Error document:
error.html

### 4. Configure Public Access
A bucket policy was added to allow public read access.

This allows users on the internet to access the website.

### 5. Access Website via S3 Endpoint
The website can be accessed through the S3 website endpoint URL.

### 6. Configure CloudFront Distribution
CloudFront was configured to distribute the website globally and improve performance.

CloudFront retrieves content from the S3 bucket and serves it through its CDN network.

## Website Features
- Simple travel blog layout
- Responsive design
- Styled using CSS
- Hosted fully on AWS cloud infrastructure

## Example Page Sections
- Header
- Welcome Section
- Places I Love
- Footer

## Learning Outcomes
Through this project I learned:

- How to create and configure an S3 bucket
- How to enable static website hosting
- How to configure bucket policies
- How to deploy a static website
- How to use CloudFront as a CDN
- Basic cloud deployment architecture

## Future Improvements
- Add custom domain
- Enable HTTPS using ACM
- Add CI/CD pipeline with GitHub Actions
- Automate deployment using Terraform

## Author
Ashrith

## Project Type
AWS Cloud / DevOps Beginner Project
