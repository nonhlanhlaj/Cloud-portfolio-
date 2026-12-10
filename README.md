# Cloud Portfolio: Static Website on AWS

A personal portfolio site hosted on AWS using a private S3 bucket and Amazon CloudFront.

**Live site:** [View my portfolio](https://dz6mn4jbybz7d.cloudfront.net)

## Architecture

Visitor → CloudFront (HTTPS) → Origin Access Control → private S3 bucket

- **Amazon S3** stores the website files (`index.html`).
- **Amazon CloudFront** delivers the site over HTTPS from edge locations around the world.
- **Origin Access Control (OAC)** lets only CloudFront read from the bucket, so the bucket is never public.

## What I did

1. Created an S3 bucket in `us-east-1` with **Block all public access** left on.
2. Wrote a simple HTML page and uploaded it to the bucket.
3. Created a CloudFront distribution with the S3 bucket as its origin and OAC enabled.
4. Let CloudFront update the bucket policy so only my distribution can read the files.
5. Set `index.html` as the **default root object**.
6. Used a CloudFront **invalidation** to refresh cached content after updating the page.
7. Chose the CloudFront Free plan, which keeps this project at $0/month.

## Security

- The S3 bucket stays private, and opening the bucket URL directly returns Access Denied.
- All traffic is served over HTTPS.
- AWS security protections are enabled on the CloudFront distribution.

## What I learned

- How S3, CloudFront and bucket policies work together
- Why OAC is the recommended way to serve private S3 content
- How CloudFront caching works and how invalidations refresh it
- How to check costs before creating resources

## Next steps

- Add a custom domain with Route 53 and an ACM certificate
- Expand the page with projects and certifications

## Files

- `index.html`: the portfolio page
- <img width="1169" height="2418" alt="IMG_7940" src="https://github.com/user-attachments/assets/730ef1ec-b177-44f6-8f9f-68d52ceb3366" />
<img width="1312" height="1199" alt="72E8B16D-5CC0-44DB-A71D-876844410787" src="https://github.com/user-attachments/assets/6c944fd4-feaa-42d1-86b4-95322b4b1603" />
