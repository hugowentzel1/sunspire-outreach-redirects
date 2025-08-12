# Sunspire Outreach Redirects

Simple redirect service that handles personalized URLs for cold email campaigns.

## How it works

Any path like `/acmesolar-k93h` gets redirected to:
`https://sunspiredemo.com/?company=acmesolar-k93h&utm_source=cold&utm_medium=email&utm_campaign=demo_v1`

## Deployment

Deploy to Vercel and point `demo.sunspiredemo.com` to this project.

## Usage

Create personalized links like:
- `https://demo.sunspiredemo.com/acmesolar-k93h`
- `https://demo.sunspiredemo.com/greensolar-xyz`
- `https://demo.sunspiredemo.com/sunpower-abc`

Each redirects to your demo with the company name as a parameter.
