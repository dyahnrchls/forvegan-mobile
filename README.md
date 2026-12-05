# ForVegan 🌱 Mobile

**Scan a product's ingredient list and find out if it's vegan.**

ForVegan is a React Native app that reads ingredient labels with Google Vision OCR and checks every ingredient against a dataset of 1,003 vegan and non-vegan ingredients. I built it as my bachelor's thesis at Bakrie University, together with its API and an [admin site](https://github.com/dyahnrchls/forvegan-web).

<p align="center">
  <img src="docs/home.jpg" alt="ForVegan home screen" width="240">
  &nbsp;&nbsp;
  <img src="docs/crop.jpg" alt="Cropping the photo to the ingredient list" width="240">
</p>

## Features

- 📷 **Scan or upload:** take a photo of the ingredient list, or pick one from the gallery
- ✂️ **Crop to the ingredients:** frame only the ingredient list, so OCR doesn't read the rest of the package
- ✅ **Clear results:** **Vegan**, **Non-Vegan**, or **Unidentified** when the photo isn't a food label
- 🛡️ **Safe by default:** ingredients the database doesn't know yet are saved as "unknown" and counted as not vegan until an admin labels them

## How it works

![ForVegan app flow](docs/app-flow.jpg)

1. The user takes or picks a photo and crops it to the ingredient list.
2. The app uploads the image to the ForVegan API (Express).
3. The API sends it to **Google Vision OCR**, which returns the text.
4. Each ingredient is matched against the dataset in **PostgreSQL**.
5. The app shows the result.

## Results

Tested with 13 food products (6 vegan, 7 non-vegan) and 3 non-food items, both by upload and by camera:

- **30 of 32** test scans classified as expected
- Adding the **crop step** took vegan products recognized from **0 to 6 of 7**, because OCR no longer read the whole package

## Tech stack

| Part | Tech |
| --- | --- |
| Mobile app | React Native, TypeScript, React Navigation, Axios |
| API | Node.js, Express, PostgreSQL |
| Text recognition | Google Cloud Vision API (OCR) |
| Dataset | Python, BeautifulSoup, Pandas: 1,003 ingredients from PETA, Vegan Peace, VRG, Vegan.com and Kaggle |

## Run it locally

Requirements: Node.js, Yarn, and an Android or iOS setup for React Native ([guide](https://reactnative.dev/docs/set-up-your-environment)).

```bash
git clone https://github.com/dyahnrchls/forvegan-mobile.git
cd forvegan-mobile
yarn install

# iOS only
cd ios && pod install && cd ..

yarn android   # or: yarn ios
```

<!-- TODO: add how to point the app at the API (env variable or config file) -->

## Try it

<!-- TODO: add the APK / Expo link once the app is published -->
Coming soon.

## Related

- 🖥️ **Admin site:** [forvegan-web](https://github.com/dyahnrchls/forvegan-web)
- 📄 **Thesis:** *FORVEGAN: Mobile Application Based on Optical Character Recognition for Vegan-Friendly Product Composition Classification*, Bakrie University

## Author

**Dyah Noorcholisa** · Full-stack engineer, frontend at heart
[LinkedIn](https://linkedin.com/in/dyahnrchls) · [GitHub](https://github.com/dyahnrchls)

---

Started from [react-native-typescript-boilerplate](https://github.com/kuraydev/react-native-typescript-boilerplate) (MIT).
