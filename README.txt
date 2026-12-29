CLOUDSTART STATIC WEBSITE — AWS S3 PRACTICE

Files:
- index.html   Main website page (S3 index document)
- style.css    Website styling
- script.js    Small browser-side enhancement

LOCAL PREVIEW:
Open index.html in your browser.

UPLOAD TO S3:
1. Extract this ZIP file.
2. Open a terminal in the extracted folder.
3. Run:
   aws s3 sync . s3://YOUR-BUCKET-NAME

For private S3 + CloudFront:
- Keep S3 Block Public Access enabled.
- Do not add a public bucket policy or public ACL.
- Configure CloudFront with an S3 REST origin and Origin Access Control (OAC).
- Grant the CloudFront distribution s3:GetObject access in the bucket policy.
- Set index.html as the CloudFront default root object.

This is a static demo site. Do not add secrets or private data to frontend files.
