# Information

<!-- Statements listed earlier take priority over later ones -->

## About us
Open Food Facts is a free, open, collaborative database of food products from around the world, with ingredients, allergens, nutrition facts, and all the information that can be found on product labels. Data is crowd-sourced by contributors worldwide and often verified directly by producers. It is available under the Open Database License (ODbL).

## Organic food
To check if a food product is certified organic, call GET https://world.openfoodfacts.org/api/v2/product/{barcode}.json?fields=code,product_name,brands,labels_tags,ingredients_analysis_tags and look at the `labels_tags` array in the response. If it contains "en:organic", "en:eu-organic", "en:ab-agriculture-biologique", or "en:usda-organic", the product is certified organic. If `labels_tags` is present and non-empty but does not contain any of these, the product is not certified organic.

## Ingredients
To check if a food product contains palm oil, call GET https://world.openfoodfacts.org/api/v2/product/{barcode}.json?fields=code,product_name,brands,labels_tags,ingredients_analysis_tags and look at the `ingredients_analysis_tags` array in the response. If it contains "en:palm-oil", the product contains palm oil. If it contains "en:palm-oil-free", the product does not contain palm oil.