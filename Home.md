
- **Endpoint: http://52.78.33.141:8080**
- [API Specifications_Excel](https://docs.google.com/spreadsheets/d/166gWTtji3_rID18eB6N-i768UuyrGH7B/edit?usp=sharing&ouid=114148598354980913630&rtpof=true&sd=true)

## APIs
### Universal

**Web/Mobile Menu View** 
| Method | Feature | URL  | Complete
| ----- |  ---- | ---- | ---- |
| GET | [Get all menu](https://github.com/wonjunlim1/QR-Mondrian/wiki/Get-all-menu) | `/menu/:restaurant_id/:branch_id/:table_number/`|✅|

**Web/Mobile Menu Details View**
| Method | Feature | URL  | Complete
| ----- |  ---- | ---- | ---- |
| GET | [Get menu details](https://github.com/wonjunlim1/QR-Mondrian/wiki/Get-menu-details) | `/menu/:restaurant_id/:branch_id/:table_number/:menu_id/`|✅|


### Mobile

**Cart View**
| Method | Feature | URL  | Complete
| ----- |  ---- | ---- | ---- |
| GET | [Get past orders](https://github.com/wonjunlim1/QR-Mondrian/wiki/Get-past-orders) | `/cart_m/:restaurant_id/:branch_id/:table_number/`| ✅|
| POST | [Post current order](https://github.com/wonjunlim1/QR-Mondrian/wiki/Post-current-order) | `/cart_m/:restaurant_id/:branch_id/:table_number/`|✅|


### Web

**Default/Order View** 
| Method | Feature | URL  | Complete
| ----- |  ---- | ---- | ---- |
| GET | [Get all orders](https://github.com/wonjunlim1/QR-Mondrian/wiki/Get-all-orders) | `/order_w/:restaurant_id/:branch_id/`|✅|
| PUT | [Update order status](https://github.com/wonjunlim1/QR-Mondrian/wiki/Update-order-status) | `/order_w/:restaurant_id/:branch_id/`|✅|

**Menu View** 
| Method | Feature | URL  | Complete
| ----- |  ---- | ---- | ---- |
| PUT | [Update menu status](https://github.com/wonjunlim1/QR-Mondrian/wiki/Update-menu-status) | `/menu_w/:restaurant_id/:branch_id/status`|✅|
| DELETE | [Delete menu or category](https://github.com/wonjunlim1/QR-Mondrian/wiki/Delete-menu-or-category) | `/menu_w/:restaurant_id/:branch_id/request_type/:request_id`|✅|

**Menu Display Order Edit View** 
| Method | Feature | URL  | Complete
| ----- |  ---- | ---- | ---- |
| POST | [Create new category](https://github.com/wonjunlim1/QR-Mondrian/wiki/Create-new-category) | `/menu_w/:restaurant_id/:branch_id/category`|✅|
| PUT | [Edit display order](https://github.com/wonjunlim1/QR-Mondrian/wiki/Edit-display-order) |  `/menu_w/:restaurant_id/:branch_id/display_order`|✅|

**Menu Add View** 
| Method | Feature | URL  | Complete
| ----- |  ---- | ---- | ---- |
| POST | [Create new menu](https://github.com/wonjunlim1/QR-Mondrian/wiki/Create-new-menu) | `/menu_w/:restaurant_id/:branch_id/menu`|✅|

**Menu Edit View** 
| Method | Feature | URL  | Complete
| ----- |  ---- | ---- | ---- |
| PUT | [Edit menu](https://github.com/wonjunlim1/QR-Mondrian/wiki/Edit-Existing-Menu) |  `/menu_w/:restaurant_id/:branch_id/:menu_id/menu`|✅|