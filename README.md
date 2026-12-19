# SnapCook

SnapCook is a Flask capstone project that helps you decide what to cook with the ingredients you already have. Photograph one ingredient at a time, review your pantry, then find recipes that need at most two additional ingredients.

![SnapCook dashboard showing eight ingredients in Maya's demo pantry](docs/screenshots/pantry.png)

| Home | Ingredient scanner |
| --- | --- |
| ![SnapCook home page with Scan Now and Login options](docs/screenshots/home.png) | ![Ingredient scanner with camera and upload controls](docs/screenshots/scan.png) |

## How it works

1. **Build a pantry.** Register and sign in. Each account has its own inventory.
2. **Scan an ingredient.** Choose **Scan New** and select a photo. The app submits it automatically. A local MobileNetV2 classifier predicts one of 53 labels. The app saves the prediction if its confidence reaches 60% and the name is new to your pantry.
3. **Review the list.** Correct a misclassified item with the pencil icon or remove an ingredient after using it.
4. **Find recipes.** **Cook Now** sends ingredient names to Spoonacular. SnapCook requests up to 15 candidates, keeps those missing zero to two ingredients, and fetches their details. The **Veg** and **Non-Veg** tabs show cooking time, servings, ingredient counts and links to the original recipes.

## Architecture

```mermaid
flowchart LR
    UI["Browser · Bootstrap and JavaScript"] <-->|"Forms and HTML"| App["Flask and Jinja"]
    App <-->|"Users and pantry items"| DB[("SQLite or PostgreSQL")]
    App -->|"Photo"| Model["Local MobileNetV2"]
    Model -->|"Label and confidence"| App
    App -->|"Ingredient names and recipe IDs"| API["Spoonacular API"]
    API -->|"Matches and details"| App
```

| Technology | Role |
| --- | --- |
| Flask, Jinja and Bootstrap | Handle requests and render responsive pages with a camera preview and editable pantry cards. |
| Flask-Login and Werkzeug | Manage sessions and hash passwords. |
| Flask-SQLAlchemy | Store account and inventory records in SQLite locally or PostgreSQL via `DATABASE_URL`. |
| Pillow, NumPy and TensorFlow/Keras | Load and resize photos, normalize pixels and run the [bundled classifier](food_model.keras). |
| Requests and Spoonacular | Look up existing recipes by ingredient and retrieve their details. |

## Run locally

Use Python 3.11 and a fresh virtual environment. The trained model is included. You can scan and manage ingredients without an API key.

```sh
git clone https://github.com/SumanKamti/snapcook-ai.git
cd snapcook-ai
python -m venv .venv
```

Activate the environment in PowerShell with `.\.venv\Scripts\Activate.ps1` or on macOS/Linux with `source .venv/bin/activate`. Then run the following from the repository root.

```sh
python -m pip install -r requirements.txt
python app.py
```

Open [127.0.0.1:5000](http://127.0.0.1:5000) and register. On first launch, Flask creates the tables in `instance/pantry.db`.

For recipe search, copy [.env.example](.env.example) to `.env`, set `SPOONACULAR_API_KEY` to your [Spoonacular API key](https://spoonacular.com/food-api) and restart the app. Keep `.env` private. The app generates a new session key at startup unless you set `SECRET_KEY`. To use PostgreSQL, point `DATABASE_URL` at an existing database.

## Model and results

The [training notebook](train.ipynb) splits images by class into roughly 80% training and 20% validation. It uses a frozen MobileNetV2 backbone pretrained on ImageNet, global average pooling, a 128-unit dense layer and a 53-class softmax output. Images are resized to 224 × 224 RGB and scaled to [0, 1]. Training adds rotations, zoom and horizontal flips.

| Split | Images | Accuracy at epoch 10 | Loss |
| --- | ---: | ---: | ---: |
| Training | 2,480 | 90.40% | 0.3755 |
| Validation | 627 | 57.58% | 1.6749 |

These figures come from the notebook's saved run. There is no separate test score. The gap suggests overfitting, so even a confident prediction can be wrong. The 60% cutoff controls which predictions enter the pantry.

The original photos are not included. To experiment with training, place images in `my_photos/<class name>/` and run the notebook from the project root. Training overwrites `food_model.keras`. Keep the class order consistent with [ai_engine.py](ai_engine.py).

## Limitations and next steps

- The classifier assumes a single supported ingredient per photo. More varied lighting and backgrounds, plus a separate test set, would help evaluate real kitchen photos.
- Pantry entries track names only. Quantities and expiry dates would make it easier to prioritize ingredients.
- Recipe availability depends on Spoonacular's catalog and API quota. The interface also loads styles, fonts and images from external services.

## Credits

**Suman Kamti** and **Sagar** contributed to this capstone project. SnapCook uses ImageNet-pretrained MobileNetV2 weights, Spoonacular recipe data, Bootstrap Icons and Unsplash photography.

All rights reserved.
