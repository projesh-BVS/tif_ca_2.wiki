[Go Back to Project Structure](./wiki/Project-Structure)

## Overview
The `next.config.js` file is a configuration file for Next.js, the React framework being used in this web application. This configuration file allows you to customize various aspects of your Next.js application, such as image optimization and external image loading.

## Configuration Details

### images
The `images` property within the `nextConfig` object is used to configure image optimization settings for the Next.js application. 

#### formats
- **Description:** Specifies the image formats that the application should support and optimize.
- **Supported Formats:** 
  - `image/avif`
  - `image/webp`

#### remotePatterns
- **Description:** Defines a list of remote image patterns that the application is allowed to load images from. This is particularly useful for loading images from external sources while ensuring security and performance optimization.
- **Properties:**
  - `protocol`: Specifies the protocol to use for the remote image sources. In this case, it is set to `https`.
  - `hostname`: Specifies the hostname pattern for the remote image sources. The pattern `**.**.amazonaws.com` allows loading images from any subdomain of `amazonaws.com`.

## Recommended Configuration
The following is the content of the `next.config.js` file:

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
    images: {
        formats: ['image/avif', 'image/webp'],
        remotePatterns: [
            {
                protocol: 'https',
                hostname: '**.**.amazonaws.com'
            }
        ]
    }
}

module.exports = nextConfig
```