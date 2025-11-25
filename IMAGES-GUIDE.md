# Image Guide for Elite Roofing Website

This document explains the images used in the website and how to replace them with your own photos.

## Current Images (Using Unsplash)

The website currently uses high-quality stock photos from Unsplash. These are free to use but generic. For the best results, replace them with actual photos of your roofing projects.

### Image Locations

#### 1. Hero Background Image
- **File**: `index.html` line 40
- **Current URL**: `https://images.unsplash.com/photo-1632778149955-e80f8ceca2e8?w=1920&q=80`
- **Description**: Main hero section background showing roofing work
- **Recommended Size**: 1920x1080px (Full HD)
- **Format**: JPG or WebP
- **Usage**: Background image for the hero section

#### 2. About Section Image
- **File**: `index.html` line 164
- **Current URL**: `https://images.unsplash.com/photo-1621905252507-b35492cc74b4?w=800&q=80`
- **Description**: Professional roofing team at work
- **Recommended Size**: 800x600px
- **Format**: JPG or WebP
- **Usage**: Shows your team or work in progress

#### 3. Gallery Images (6 total)

**Gallery Image 1 - Residential Roof Installation**
- **File**: `index.html` line 212
- **Current URL**: `https://images.unsplash.com/photo-1632778149955-e80f8ceca2e8?w=600&q=80`
- **Recommended Size**: 600x450px

**Gallery Image 2 - Metal Roof Installation**
- **File**: `index.html` line 217
- **Current URL**: `https://images.unsplash.com/photo-1558618666-fcd25c85cd64?w=600&q=80`
- **Recommended Size**: 600x450px

**Gallery Image 3 - Storm Damage Repair**
- **File**: `index.html` line 222
- **Current URL**: `https://images.unsplash.com/photo-1621905252507-b35492cc74b4?w=600&q=80`
- **Recommended Size**: 600x450px

**Gallery Image 4 - Tile Roof Replacement**
- **File**: `index.html` line 227
- **Current URL**: `https://images.unsplash.com/photo-1628624747186-a941c476b7ef?w=600&q=80`
- **Recommended Size**: 600x450px

**Gallery Image 5 - Flat Roof Installation**
- **File**: `index.html` line 232
- **Current URL**: `https://images.unsplash.com/photo-1615971677499-5467cbab01c0?w=600&q=80`
- **Recommended Size**: 600x450px

**Gallery Image 6 - Gutter Installation**
- **File**: `index.html` line 237
- **Current URL**: `https://images.unsplash.com/photo-1600585154340-be6161a56a0c?w=600&q=80`
- **Recommended Size**: 600x450px

## How to Replace Images

### Option 1: Use Your Own Images (Recommended)

1. **Take or collect photos** of your actual roofing projects
2. **Optimize images** using tools like:
   - TinyPNG (https://tinypng.com)
   - Squoosh (https://squoosh.app)
   - ImageOptim (Mac)
   
3. **Save images** to the `images/` folder with descriptive names:
   ```
   images/
   ├── hero-background.jpg
   ├── about-team.jpg
   ├── gallery-residential.jpg
   ├── gallery-metal-roof.jpg
   ├── gallery-storm-repair.jpg
   ├── gallery-tile-roof.jpg
   ├── gallery-flat-roof.jpg
   └── gallery-gutters.jpg
   ```

4. **Update HTML** image sources:
   ```html
   <!-- Change from: -->
   <img src="https://images.unsplash.com/..." alt="...">
   
   <!-- To: -->
   <img src="images/hero-background.jpg" alt="...">
   ```

### Option 2: Use Different Stock Photos

You can use stock photos from these free sources:
- **Unsplash** (https://unsplash.com) - Free high-quality images
- **Pexels** (https://pexels.com) - Free stock photos
- **Pixabay** (https://pixabay.com) - Free images

Search for terms like:
- "roofing installation"
- "roof repair"
- "construction workers"
- "house roof"
- "roofing contractor"

### Option 3: Keep Current Unsplash URLs

The current Unsplash URLs will continue to work. However, for better performance and reliability, it's recommended to download and host the images yourself.

## Image Optimization Tips

### Recommended Image Sizes
- **Hero Background**: 1920x1080px (landscape, 16:9 ratio)
- **About Image**: 800x600px (landscape, 4:3 ratio)
- **Gallery Images**: 600x450px (landscape, 4:3 ratio)

### File Size Targets
- Hero: Under 300KB
- About: Under 150KB
- Gallery: Under 100KB each

### Best Practices
1. **Use JPG** for photos (smaller file size)
2. **Use WebP** for even better compression (modern format)
3. **Compress images** before uploading (aim for 80% quality)
4. **Use descriptive alt text** for accessibility
5. **Maintain consistent aspect ratios** for visual harmony
6. **Show actual work** - Use real project photos when possible

## Aspect Ratios

The website is designed for these aspect ratios:
- Hero: 16:9 (widescreen)
- About: 4:3 (standard)
- Gallery: 4:3 (standard)

These ratios ensure images display properly without stretching or cropping issues.

## Adding More Gallery Images

To add more images to the gallery:

1. Open `index.html`
2. Find the gallery section (around line 210)
3. Copy an existing gallery item:
   ```html
   <div class="gallery-item">
       <img src="images/your-new-image.jpg" alt="Description" class="gallery-img">
       <div class="gallery-overlay">
           <h4>Your Project Title</h4>
           <p>Project Description</p>
       </div>
   </div>
   ```
4. Paste it before the closing `</div>` of `gallery-grid`

## Accessibility (Alt Text)

Always include descriptive alt text for images:

**Good Examples:**
- "Professional roofer installing asphalt shingles on residential home"
- "Metal roofing installation on commercial building"
- "Team of roofers repairing storm damage"

**Bad Examples:**
- "Image"
- "Photo"
- "" (empty)

## Performance Considerations

### Lazy Loading
The JavaScript already includes lazy loading support. To enable it:

1. Add `loading="lazy"` to image tags:
   ```html
   <img src="images/photo.jpg" alt="..." loading="lazy">
   ```

2. Or use data-src for JavaScript-based lazy loading:
   ```html
   <img data-src="images/photo.jpg" alt="..." class="lazy">
   ```

### Responsive Images

For better mobile performance, you can use responsive images:

```html
<img 
    src="images/hero-mobile.jpg"
    srcset="images/hero-mobile.jpg 768w,
            images/hero-tablet.jpg 1024w,
            images/hero-desktop.jpg 1920w"
    sizes="100vw"
    alt="Description">
```

## Need Help?

- Image optimization: Use https://squoosh.app
- Stock photos: Use https://unsplash.com/s/photos/roofing
- Resize images: Use https://www.iloveimg.com/resize-image

---

**Pro Tip**: Before-and-after photos of your roofing projects work exceptionally well in the gallery section!
