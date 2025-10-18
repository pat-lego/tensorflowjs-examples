# Image Similarity Detector - TensorFlow.js

A simple and fast image similarity detector that runs entirely in your browser using TensorFlow.js and a pre-trained MobileNet model.

## 🚀 Quick Start

1. Open `index.html` in any modern web browser
2. Upload 3 training images that represent what you want to detect
3. Click "🚀 Process Training Images" to extract features
4. Upload a test image and click "🔍 Test Similarity"
5. Get instant similarity results!

## ✨ Features

### 🖼️ **Simple Image Upload**
- Drag & drop or click to upload images
- Visual previews of all uploaded images
- Support for common image formats (JPG, PNG, etc.)

### 🧠 **Smart Detection**
- Uses pre-trained MobileNet for feature extraction
- Cosine similarity calculation for accurate comparison
- No training required - works instantly!

### 📊 **Clear Results**
- Similarity percentage score (0-100%)
- Visual confidence bar
- Color-coded results (Green = Similar, Red = Different)
- Individual similarity scores for each training image

### ⚡ **Browser Optimized**
- Fast processing using pre-trained models
- Memory efficient - no heavy training
- Works offline once loaded
- Responsive design for all devices

## 🎯 How It Works (Smart Enhanced Algorithm)

1. **ImageNet-Standard Preprocessing**: Uses proper ImageNet normalization (mean/std) for optimal MobileNet compatibility
2. **Multi-Layer Feature Extraction**: Extracts both final and intermediate layer features for richer representation
3. **Multi-Metric Analysis**: Combines cosine similarity and Euclidean distance with intelligent weighting
4. **Identical Image Detection**: Automatically detects near-identical images (>95% raw similarity) for special processing
5. **Smart Discriminative Transform**: Applies context-aware scoring that preserves high similarities while reducing false positives
6. **Robust Aggregation**: Uses outlier-resistant averaging with statistical validation
7. **Debug Transparency**: Logs raw similarities and processing decisions for full visibility

## 📱 Use Cases

- **Quality Control**: Check if products match reference images
- **Content Moderation**: Detect similar images in uploads
- **Visual Search**: Find visually similar items
- **Authentication**: Verify images match expected appearance
- **Classification**: Simple image classification tasks

## 🎛️ Similarity Thresholds (Smart Enhanced Algorithm)

### 🟢 **70%+ Similarity - Very Similar**
- Strong visual similarity using smart multi-metric analysis
- High confidence result with intelligent identical image detection
- Images share significant visual features or are near-identical

### 🟡 **40-69% Similarity - Possibly Similar**  
- Moderate similarity detected through advanced feature comparison
- May require human judgment depending on use case
- Some visual features match but requires consideration

### 🔴 **Below 40% Similarity - Not Similar**
- Images appear visually different based on comprehensive analysis
- Low confidence match across all metrics
- Likely different subjects, objects, or visual content

### 🎯 **Special Cases**
- **Identical Images**: Automatically detected (raw similarity >95%) and scored 80%+
- **Near-Identical**: Similar processing ensures high scores for very similar images

## 🔧 Technical Details

### Enhanced Model Architecture
- **Base Model**: MobileNet v2 (pre-trained on ImageNet)
- **Feature Extraction**: Multi-layer (final + intermediate features)
- **Feature Vector Size**: 1024 + intermediate dimensions
- **Input Size**: 224x224 pixels (auto-resized with advanced normalization)
- **Similarity Metrics**: 
  - Cosine similarity (both feature sets)
  - Euclidean distance (both feature sets)
  - Weighted combination with discriminative transform
  - Robust outlier-resistant averaging

### Browser Compatibility
- ✅ Chrome 60+ (Recommended)
- ✅ Firefox 60+
- ✅ Safari 12+
- ✅ Edge 79+

### Performance
- **Model Loading**: ~2-3 seconds (first time only)
- **Feature Extraction**: ~200-500ms per image (ImageNet normalized)
- **Similarity Calculation**: <10ms with debug logging
- **Memory Usage**: ~50-100MB
- **Identical Image Detection**: Automatic with 95%+ raw similarity threshold

## 💡 Tips for Best Results

1. **Quality Images**: Use clear, well-lit images
2. **Similar Angles**: Try to use consistent viewpoints
3. **Consistent Lighting**: Similar lighting conditions help
4. **Focus on Subject**: Crop images to focus on the main subject
5. **Avoid Text**: Works best with visual content rather than text

## 🚫 Limitations

- Works best with photographic content
- May struggle with abstract art or text-heavy images
- Similarity is based on visual features, not semantic meaning
- Requires JavaScript and modern browser support

## 🛠️ Troubleshooting

**Model won't load?**
- Check internet connection (needed for initial model download)
- Try refreshing the page
- Ensure browser supports WebGL

**Poor similarity results?**
- Check browser console (F12) for raw similarity scores and debug info
- Look for "🎯 Detected likely identical images" message for identical image tests
- Try using more similar training images
- Ensure images are clear and well-cropped
- Consider different camera angles/lighting

**Identical images showing low similarity?**
- Check console for raw similarity scores (should be >95% for identical images)
- Ensure proper image formats (JPG/PNG work best)
- Try refreshing the page and re-uploading images

**Slow performance?**
- Close other browser tabs
- Use smaller image files
- Try on a more powerful device

---

**Ready to detect image similarity? Just open the app and start uploading! 📸✨**
