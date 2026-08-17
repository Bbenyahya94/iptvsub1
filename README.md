# IPTVSub static website

Complete static HTML/CSS/JS site for iptvsub.cc. No build step is required.

## Required launch edits

Search and replace: {{WHATSAPP_NUMBER}}, {{SUPPORT_EMAIL}}, {{SUPPORT_HOURS}}, all price placeholders, and testimonial placeholders. Do not publish Product/Offer or review schema until real verified data is available.

## Branding and media

Replace assets/brand/logo.svg, logo-dark.svg and favicon.svg while preserving their filenames and viewBox proportions. Replace assets/images/hero-poster.webp and hero-mobile.webp with licensed originals. Optional video paths are assets/video/hero.webm and hero.mp4.

## Coolify

Push this folder to GitHub, create a Dockerfile resource in Coolify, expose port 80, and attach iptvsub.cc.
