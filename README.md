# Healthybyte — your virtual bistro

Healthybyte is a PHP/MySQL restaurant-ordering college project. It includes
customer signup and login, a food catalog, a shopping cart, checkout, order
history, and administrative pages for products and orders.

This repository contains the original project and small maintenance improvements.
It is an educational prototype; it is not a production-ready ordering service.

## Requirements

- A local Apache/PHP/MySQL environment, such as [XAMPP](https://www.apachefriends.org/).
- PHP with the MySQLi extension enabled.
- The original `db1` database schema and seed data. **These are not included in
  this repository**, so a clone alone is not enough to run the full application.

## Local setup

1. Clone or download the repository into XAMPP's `htdocs` directory, using
   `healthybyte` as the local folder name:

   ```sh
   git clone https://github.com/NimeshPatel33/Healthybyte.git healthybyte
   ```

   On a typical Windows installation, the resulting directory is
   `C:\xampp\htdocs\healthybyte`.

2. Copy the contents of `healthyassets/` into a folder named `assest/` at the
   project root. The application uses that exact spelling in its asset and
   upload paths. For example, `healthyassets/css/` becomes `assest/css/`.

3. Start Apache and MySQL in the XAMPP control panel.

4. Open `http://localhost/phpmyadmin/` and import the original database into
   `db1`. The original project instructions refer to six tables:
   `cart`, `formtest`, `order`, `products`, `sales`, and `sugg`.
   Creating empty tables with these names is insufficient: their columns and
   relationships must match the application's queries. The old `db1.pdf`
   and Canvas installer mentioned in earlier instructions are not supplied here.

5. Check the database settings before running locally. The current code assumes
   host `localhost`, database `db1`, user `root`, and an empty password.
   These settings appear in `config.php` and in some individual PHP pages,
   including `log.php` and `signup.php`.

6. Ensure `assest/uploaded_img/` and `assest/uploaded_img/user/` exist and
   are writable by the local web server. Open
   `http://localhost/healthybyte/log.php`, then use the signup link to create
   a local test account.

The catalog will be empty without product data. Use the original seed data or
the local product administration pages to add sample products. Use test data
while working on this prototype.

## Repository guide

| Path | Purpose |
| --- | --- |
| `log.php`, `signup.php` | Customer login and registration |
| `products.php`, category pages | Food catalog |
| `cart.php`, `checkout.php` | Cart and order submission |
| `admin.php`, `ad.php`, `ordertak.php` | Product and order administration |
| `config.php` | Shared database connection |
| `healthyassets/` | Styles, scripts, images, and upload directories |
| `composer.json`, `composer.lock`, `vendor/` | PHP dependencies |
| `phpmailer/` | Bundled email library |

## Known limitations

- A database schema/seed export still needs to be supplied for reproducible setup.
- Authentication, authorization, and database handling are legacy prototype code
  and need review before any public deployment.
- Database settings are duplicated across multiple pages.

## Contributing

Report a reproducible problem with the affected page, expected behavior, and
local PHP/MySQL versions. Keep pull requests focused on one improvement and
describe how it was checked. A sanitized database schema and clearer local
setup are useful next contributions. Do not commit credentials or real user data.

For PHP changes, run `php -l path/to/changed-file.php` and check the affected
flow with a local test database.

## License and third-party components

Original Healthybyte contributions are licensed under the [MIT License](LICENSE).
Existing third-party source, designs, images, and assets retain their original
notices and terms; the project license does not relicense them.

Bundled dependencies include mPDF (GPL-2.0-only), PHPMailer (LGPL-2.1), and
MIT-licensed Composer dependencies. See `composer.lock`,
[`vendor/mpdf/mpdf/LICENSE.txt`](vendor/mpdf/mpdf/LICENSE.txt),
[`phpmailer/LICENSE`](phpmailer/LICENSE), and the notices included with
each dependency. Preserve those notices when redistributing the project.
