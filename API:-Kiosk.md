# API: Kiosk
## Models:
### Product:
Fields: name (String); price (Decimal); image (Image path)
* `api/kiosk/product/`: lists all products
* `api/kiosk/product/<id>/`: endpoint single product (read only)
### Favorite:
Fields: user (User id); product (Product id); position (Int)
* `api/kiosk/favorite/`: lists all favorites
* `api/kiosk/favorite/<favorite id>/`: endpoint for specific favorite
* `api/kiosk/favorite/user/<user_id>/`: lists all favorites for a given user
### 