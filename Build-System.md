# 🔨 Build System

VueVN's build system provides production-ready optimization with single-file outputs and **location-centric asset management**.

## ⚡ Production Build Process

```bash
npm run build my-project
```

### Location-Centric Build Pipeline

1. **📍 Location Scanning** - Scan all project locations and global resources
2. **🔄 Code Generation** - Generate TypeScript indexes and location manifests
3. **🖨️ Asset Copying** - Copy assets to `public/` with location-based paths
4. **✅ Type Checking** - Validate TypeScript compilation (may show UI warnings)  
5. **📦 Vite Build** - Bundle and optimize JavaScript/CSS with Tailwind
6. **📄 Single File** - Create self-contained HTML file with embedded assets
7. **📊 Build Report** - Generate size and performance metrics

### Build Output (Location-Centric)

```
dist/
├── game.html          # Single-file game build (145.48 kB optimized)
├── global/            # Global assets
│   ├── images/        # Global UI, menus, intro
│   └── sounds/        # Global sound effects
├── bedroom/           # Location-specific assets
│   ├── images/        # Bedroom backgrounds, sprites
│   └── sounds/        # Bedroom ambient sounds
├── city/              # City location assets
│   ├── images/
│   └── sounds/
└── [other-locations]/ # Additional location assets
```

**Asset Path Structure:**
- Global assets: `/global/images/intro/hall.png`
- Location assets: `/bedroom/images/background/morning.png`

## 🎯 Development vs Production Architecture

### Development Environment
- **Single Vite dev server** at http://localhost:5173
- **Editor interface** with integrated floating game window
- **Shared Pinia state** between editor and game for seamless testing
- **Real-time editing** with immediate game window updates

### Production Build
VueVN builds to a **single HTML file** (`game.html`) containing:
- Complete Vue 3 application with location-centric engine
- All TypeScript/JavaScript code (engine + generated indexes)
- CSS styles (Tailwind CSS purged and optimized)
- Project configuration and location manifests
- Asset references to location-based external files

**Benefits:**
- Easy deployment and distribution
- No server requirements (just copy dist/ folder)
- Offline-capable visual novels
- Simple hosting on any web server
- Location-based asset caching for performance

## ⚙️ Build Configuration

### Environment Variables

```bash
# Required for all builds
VUEVN_PROJECT=my-project npm run build my-project

# Optional optimization flags
NODE_ENV=production        # Enable production optimizations
VITE_BUILD_ANALYZE=true   # Generate bundle analysis
VITE_MINIFY=true          # Enable aggressive minification
```

### Vite Configuration

```javascript
// vite.config.js
export default defineConfig({
  build: {
    // Single-file output
    rollupOptions: {
      output: {
        inlineDynamicImports: true
      }
    },
    
    // Asset handling
    assetsDir: 'assets',
    copyPublicDir: false,
    
    // Optimization
    minify: 'terser',
    cssCodeSplit: false,
    
    // Performance budgets
    chunkSizeWarningLimit: 1000
  },
  
  plugins: [
    vue(),
    viteSingleFile(), // Creates single HTML file
    // Asset optimization plugins
  ]
});
```

## 📊 Asset Management

### Image Optimization

**Automatic Processing:**
- PNG/JPG compression
- WebP conversion for modern browsers
- Responsive image generation
- Sprite sheet optimization

```typescript
// Asset processing pipeline
const assetPipeline = {
  images: {
    formats: ['webp', 'png', 'jpg'],
    quality: 85,
    progressive: true
  },
  audio: {
    formats: ['mp3', 'ogg'],
    bitrate: '128k'
  }
};
```

### Asset Organization

```
projects/my-project/assets/
├── images/
│   ├── background/        # Background images
│   ├── characters/        # Character sprites  
│   └── cg/               # Special CG artwork
├── sounds/
│   ├── music/            # Background music
│   ├── effects/          # Sound effects
│   └── voices/           # Voice acting
└── videos/               # Cutscenes and intros
```

**Build Processing:**
- Assets automatically copied to `dist/assets/`
- Path references updated in code
- Unused assets eliminated (tree-shaking)
- File fingerprinting for caching

## 🔧 Build Scripts Deep Dive

### Master Build Script

```typescript
// scripts/build.cts
const projectName = process.argv[2];
const env = { ...process.env, VUEVN_PROJECT: projectName };

try {
  // 1. Generate TypeScript files
  execSync('tsx scripts/generate.cts', { stdio: 'inherit', env });
  
  // 2. Build with Vite
  execSync('vite build', { stdio: 'inherit', env });
  
  // 3. Copy and optimize assets
  execSync('tsx scripts/copy-assets.cts', { stdio: 'inherit', env });
  
  console.log(`✅ Build complete: ${projectName}`);
} catch (error) {
  console.error('❌ Build failed');
  process.exit(1);
}
```

### Asset Copy Script

```typescript
// scripts/copy-assets.cts
import { copyFileSync, mkdirSync } from 'fs';
import { resolve } from 'path';

const projectPath = resolve(__dirname, '..', 'projects', process.env.VUEVN_PROJECT!);
const distPath = resolve(__dirname, '..', 'dist');

// Copy project assets to dist
const assetTypes = ['images', 'sounds', 'videos'];
assetTypes.forEach(type => {
  const srcPath = resolve(projectPath, 'assets', type);
  const destPath = resolve(distPath, 'assets', type);
  
  if (fs.existsSync(srcPath)) {
    mkdirSync(destPath, { recursive: true });
    copyRecursive(srcPath, destPath);
  }
});
```

## 📈 Performance Optimization

### Bundle Analysis

```bash
# Analyze bundle size and composition
npm run build my-project
npx vite-bundle-analyzer dist/index.html
```

**Optimization Techniques:**
- Tree-shaking eliminates unused code
- CSS purging removes unused styles
- Image compression reduces asset sizes
- Code splitting (within single file)
- Minification and gzip compression

### Build Metrics

```json
{
  "buildTime": "12.4s",
  "bundleSize": "120.89 kB",
  "assets": {
    "images": "2.3 MB",
    "sounds": "1.8 MB", 
    "total": "4.2 MB"
  },
  "optimization": {
    "treeshaking": "45% reduction",
    "minification": "65% reduction",
    "cssOptimization": "78% reduction"
  }
}
```

## 🚀 Deployment Options

### Static Hosting

**Works with any static host:**
- GitHub Pages
- Netlify
- Vercel
- AWS S3 + CloudFront
- Traditional web hosting

**Setup:**
```bash
# Build and deploy
npm run build my-project
cp -r dist/* /path/to/web/server/
```

### Electron Desktop App

```bash
# Install Electron wrapper
npm install electron --save-dev

# Create desktop build
npm run build my-project
npx electron-builder --dir
```

### Mobile App (Cordova/PhoneGap)

```bash
# Prepare mobile build
npm run build my-project
cordova create mobile-app
cp dist/index.html mobile-app/www/
cordova platform add android ios
cordova build
```

## 🔍 Build Troubleshooting

### Common Issues

**❌ Build Fails - TypeScript Errors**
```
Type errors in UI components
```
**✅ Solution:**
- UI component type errors don't prevent builds
- Focus on event TypeScript correctness
- Use `npm run build` instead of `npm run check`

**❌ Asset Loading Issues**
```
Assets not found in production
```
**✅ Solution:**
- Use absolute paths: `/assets/images/bg.png`
- Ensure assets are in `projects/[name]/assets/`
- Check `VUEVN_PROJECT` environment variable

**❌ Large Bundle Size**
```
Bundle exceeds size limits
```
**✅ Solution:**
- Analyze bundle with `vite-bundle-analyzer`
- Optimize large images and audio files
- Remove unused dependencies
- Use dynamic imports for large components

### Performance Monitoring

```bash
# Monitor build performance
time npm run build my-project

# Lighthouse audit
npx lighthouse http://localhost:3000 --output html

# Bundle size tracking
npm run build my-project && du -h dist/index.html
```

## 🎯 Production Best Practices

### Pre-Build Checklist
- [ ] All events compile without errors
- [ ] Assets are properly organized and referenced
- [ ] Game state is properly initialized
- [ ] Save/load system works in development
- [ ] All navigation paths are tested

### Post-Build Verification
- [ ] Single HTML file loads correctly
- [ ] All assets load properly
- [ ] Save/load functionality works
- [ ] Performance is acceptable (< 3s load time)
- [ ] Works across different browsers

### Optimization Tips
- **Image Formats**: Use WebP for modern browsers, PNG fallbacks
- **Audio Compression**: Use MP3 at 128kbps for music, higher for effects
- **Code Organization**: Keep events modular and focused
- **Asset Lazy Loading**: Load assets only when needed
- **Caching Strategy**: Use proper cache headers for static assets

---

**Next**: Continue with your VueVN development journey.

<!-- Coming soon: Learn about [TypeScript Integration](TypeScript-Integration) for better development experience. -->