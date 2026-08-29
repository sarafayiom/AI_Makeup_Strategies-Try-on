# AI Makeup Strategies & Virtual Try-On 💄

An end-to-end Computer Vision and Deep Learning framework designed for virtual makeup simulation, personalized cosmetic recommendations, and foundation shade matching. The system combines precise facial landmark extraction, dynamic color blending (OpenCV/LAB color space), and smart rule-based recommendation engines integrated into a modern interactive web interface.

---

##  Key Features

* **Real-time Facial Landmark Extraction:** Employs MediaPipe Face Mesh for sub-pixel accuracy across key facial features (lips, eyes, cheeks, skin surface).
* **Virtual Try-On Engine:** Realistic rendering of cosmetic products including lipstick (matte/gloss finishes), eyeliner, blush, contouring, and eyelashes.
* **Foundation Swatches & Finishes Engine:** Dynamic shade matching with interactive coverage styles (Satin, Matte, Dewy Glow, Full, Light).
* **Smart Recommendation System:** Analyzes facial features, skin undertones, and optional outfit colors/occasions (e.g., Evening, Casual) to suggest curated cosmetic products.
* **Interactive UI:** Built using Gradio/Web components featuring a side-by-side "Before & After" comparison grid and catalog navigation.

---

##  Screenshots & Demonstration

<table>
  <tr>
    <td align="center" width="50%">
      <b>Virtual Try-On System</b><br><br>
      <img src="https://github.com/user-attachments/assets/4eb457e2-1f69-408b-a7b8-ce2b1e492a25" width="100%" alt="Virtual Try-On System">
    </td>
    <td align="center" width="50%">
      <b>Foundation Swatches & Finishes</b><br><br>
      <img src="https://github.com/user-attachments/assets/eb0b4f9a-f8ce-4025-a09b-697268a1edca" width="100%" alt="Foundation Swatches Engine">
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <b>Outfit Analysis & Matching</b><br><br>
      <img src="https://github.com/user-attachments/assets/7c7bbc52-cff9-4591-bdf3-e6e1449ae182" width="100%" alt="Outfit Analysis">
    </td>
    <td align="center" width="50%">
      <b>Smart Cosmetic Recommendations</b><br><br>
      <img src="https://github.com/user-attachments/assets/9d2f79fe-0b85-4038-a91a-a350a0ab4e3e" width="100%" alt="Cosmetic Recommendations">
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <b>Interactive Catalog & Controls</b><br><br>
      <img src="https://github.com/user-attachments/assets/187517be-e7b6-4a6f-9b5d-25ea1e5e0ff7" width="80%" alt="Interactive Catalog">
    </td>
  </tr>
</table>

---

## 📁 Project Structure

* **`backend/`**: Core API controllers, dynamic recommendation scripts, and product matching routines.
* **`frontend/`**: Web UI components, responsive layout setups, and style templates.
* **`libs/makeup_engine/`**: Low-level OpenCV pipeline handling facial feature detection, color space transformation (LAB/RGB), spline interpolation, and alpha blending.
* **`layers/`**: Neural network models and feature extraction modules for facial analysis.
* **`media1/palettes/`**: Curated shade matrices (e.g., Dior Palette) and color map definitions.
* **`good_photos/`**: Test datasets and reference image pairs for validation.

---

##  Usage Example

### Running the Application

1. **Launch the Interface:**
```bash
python frontend/app.py
```

2. **Python Pipeline Quickstart:**
```python
from libs.makeup_engine import FacialAnalyzer, MakeupRenderer

# Initialize face analyzer and renderer
analyzer = FacialAnalyzer()
renderer = MakeupRenderer()

# Process input image and apply lipstick/foundation
landmarks = analyzer.get_landmarks("path/to/image.jpg")
result_img = renderer.apply_makeup(
    image_path="path/to/image.jpg",
    landmarks=landmarks,
    lip_color=(180, 50, 60),
    foundation_shade="2N",
    finish_style="Satin"
)
```

---

##  How to Run Locally

1. **Clone the repository:**
```bash
git clone [https://github.com/sarafayiom/AI_Makeup_Strategies-Try-on.git](https://github.com/sarafayiom/AI_Makeup_Strategies-Try-on.git)
```

2. **Navigate to project directory:**
```bash
cd AI_Makeup_Strategies-Try-on
```

3. **Install dependencies:**
```bash
pip install -r requirements.txt
```

4. **Start the server:**
```bash
python frontend/app.py
```
