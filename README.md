# Book-Novel E-Commerce Platform

A modern Django-based e-commerce application for buying and reading books online. This platform provides a comprehensive book store experience with user authentication, shopping cart, wishlist, book reviews, and online reading capabilities.

## 📋 Table of Contents

- [Features](#features)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [API Endpoints](#api-endpoints)
- [Database Models](#database-models)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

### User Management
- User registration and login with email verification
- OTP-based email verification during registration
- User profile management with avatar support
- User activity tracking
- Secure password management

### Book Catalog
- Comprehensive book catalog with multiple filters
- Books organized by categories, authors, and historical eras
- Brand/publisher management
- Multiple book cover images per book
- PDF upload for online reading
- Advanced search functionality

### Shopping & Orders
- Shopping cart with quantity management
- Stock inventory tracking
- Wishlist functionality
- Order placement and checkout
- Order history tracking
- Order confirmation emails

### Book Reviews & Ratings
- User reviews with ratings (1-5 stars)
- Admin approval workflow for reviews
- Average rating calculation
- User feedback system

### Additional Features
- Featured and trending books display
- Book status categories (Featured, Trending, Normal)
- Responsive design with Bootstrap
- Contact and privacy pages
- Email notifications for orders and verification

## 📁 Project Structure

```
ecommerce/
├── adminapp/              # E-commerce management app
│   ├── models.py         # Book, Cart, Order, Review models
│   ├── views.py          # Cart, Checkout, Order views
│   ├── urls.py           # E-commerce routes
│   ├── cart_urls.py      # Cart management routes
│   └── management/       # Django management commands
│       └── commands/
│           └── populate_sample_data.py
├── userapp/              # User authentication app
│   ├── models.py         # User, UserProfile models
│   ├── views.py          # Login, Register, Profile views
│   ├── forms.py          # Authentication forms
│   ├── emails.py         # Email sending utilities
│   └── urls.py           # Authentication routes
├── main/                 # Main catalog app
│   ├── models.py         # (Currently empty, extend as needed)
│   ├── views.py          # Home, Category, Search views
│   ├── forms.py          # Search forms
│   └── urls.py           # Catalog routes
├── ecommerce/            # Django project settings
│   ├── settings.py       # Project configuration
│   ├── urls.py           # Main URL routing
│   ├── asgi.py          # ASGI configuration
│   └── wsgi.py          # WSGI configuration
├── templates/            # HTML templates
│   ├── base.html
│   ├── home.html
│   ├── book_detail.html
│   ├── category.html
│   ├── search_results.html
│   ├── adminapp/         # E-commerce templates
│   │   ├── cart_detail.html
│   │   ├── checkout.html
│   │   ├── order_history.html
│   │   └── wishlist.html
│   ├── userapp/          # User templates
│   │   ├── login.html
│   │   ├── register.html
│   │   ├── profile.html
│   │   └── otp_verify.html
│   ├── emails/           # Email templates
│   │   ├── order_confirmation.html
│   │   ├── otp_email.html
│   │   └── welcome_email.html
│   └── partials/         # Reusable template components
│       ├── navbar.html
│       └── footer.html
├── static/               # Static files
│   └── css/
│       └── styles.css
├── media/                # User-uploaded files
│   ├── avatars/
│   ├── book_covers/
│   └── book_pdfs/
├── manage.py             # Django management script
└── README.md             # This file
```

## 🛠 Tech Stack

- **Backend Framework**: Django 5.2.10
- **Database**: SQLite (default) / PostgreSQL (production)
- **Frontend**: HTML5, CSS3, Bootstrap
- **Authentication**: Django's built-in auth system with custom OTP verification
- **Image Processing**: Pillow
- **Email**: Django's email framework with SMTP backend
- **Version Control**: Git

## 📦 Installation

### Prerequisites
- Python 3.10 or higher
- pip (Python package manager)
- Virtual environment (recommended)

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/book-novel-ecommerce.git
   cd book-novel-ecommerce
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   
   # Activate virtual environment
   # Windows
   venv\Scripts\activate
   
   # macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install django==5.2.10
   pip install pillow
   pip install python-dotenv
   ```

4. **Apply migrations**
   ```bash
   python manage.py migrate
   ```

5. **Create a superuser account**
   ```bash
   python manage.py createsuperuser
   ```

6. **Populate sample data (optional)**
   ```bash
   python manage.py populate_sample_data
   ```

7. **Run development server**
   ```bash
   python manage.py runserver
   ```

   Access the application at `http://localhost:8000`

## ⚙️ Configuration

### Environment Variables
Create a `.env` file in the project root:
```
DEBUG=True
SECRET_KEY=your-secret-key-here
ALLOWED_HOSTS=localhost,127.0.0.1

# Email Configuration
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-password
EMAIL_USE_TLS=True

# Database
DATABASE_URL=sqlite:///db.sqlite3
```

### Database Configuration
Update `ecommerce/settings.py` for production:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'book_novel_db',
        'USER': 'postgres',
        'PASSWORD': 'your-password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

## 🚀 Usage

### Admin Interface
1. Navigate to `http://localhost:8000/admin`
2. Login with your superuser credentials
3. Manage books, categories, authors, orders, and reviews

### User Features
1. **Register**: Create new account with email verification
2. **Browse**: Explore books by category, author, or search
3. **Shopping**: Add books to cart and checkout
4. **Reviews**: Leave ratings and reviews on books
5. **Wishlist**: Save favorite books for later
6. **Read**: Access PDF books online (if available)

## 📡 API Endpoints

### Main App (Catalog)
- `GET /` - Homepage with featured and new books
- `GET /book/<slug>/` - Book detail page
- `GET /category/<slug>/` - Books by category
- `GET /author/<slug>/` - Books by author
- `GET /search/` - Search results
- `GET /about/` - About page
- `GET /contact/` - Contact page
- `GET /privacy/` - Privacy policy

### User App (Authentication)
- `POST /user/register/` - User registration
- `POST /user/login/` - User login
- `GET /user/logout/` - User logout
- `GET /user/profile/` - User profile
- `POST /user/profile/update/` - Update profile
- `POST /user/verify-otp/` - OTP verification

### Admin App (E-Commerce)
- `POST /adminapp/add-to-cart/<book_id>/` - Add book to cart
- `POST /adminapp/remove-from-cart/<item_id>/` - Remove from cart
- `GET /cart/` - View shopping cart
- `POST /cart/update-quantity/<item_id>/` - Update cart quantity
- `POST /cart/checkout/` - Proceed to checkout
- `POST /cart/place-order/` - Place order
- `GET /adminapp/order-history/` - View orders
- `POST /adminapp/add-to-wishlist/<book_id>/` - Add to wishlist
- `GET /adminapp/wishlist/` - View wishlist
- `GET /adminapp/read-book/<book_id>/` - Read PDF online

## 🗄️ Database Models

### User Related
- **User** - Django's built-in user model
- **UserProfile** - Extended user info (bio, avatar, verification status)
- **UserActivity** - Tracks user actions on the platform

### Book Catalog
- **Book** - Book information (title, author, category, price, stock)
- **Author** - Book authors
- **Category** - Book categories
- **Era** - Historical time periods for books
- **Brand** - Publishers/brands
- **ProductImage** - Multiple images per book

### E-Commerce
- **Cart** - Shopping cart per user
- **CartItem** - Items in shopping cart
- **Order** - User orders
- **Wishlist** - User wishlist items
- **BookReview** - User reviews and ratings

## 🔐 Security Considerations

- [ ] Change `DEBUG=False` in production
- [ ] Use a strong `SECRET_KEY`
- [ ] Enable HTTPS in production
- [ ] Configure ALLOWED_HOSTS properly
- [ ] Use environment variables for sensitive data
- [ ] Set up CSRF protection
- [ ] Implement rate limiting for authentication
- [ ] Use secure password hashing (Django default)

## 📧 Email Configuration

The application sends emails for:
- **OTP Verification**: During user registration
- **Order Confirmation**: After successful order placement
- **Welcome Email**: Upon successful registration

Configure email settings in `settings.py` or `.env` file.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👨‍💻 Author

Your Name - [GitHub Profile](https://github.com/yourusername)

## 🆘 Support

For support, email your-email@example.com or open an issue on GitHub.

## 🗺️ Roadmap

- [ ] Payment gateway integration (Stripe/PayPal)
- [ ] Advanced analytics dashboard
- [ ] Mobile app version
- [ ] Book recommendation engine
- [ ] Social sharing features
- [ ] Author collaboration features
- [ ] Subscription models for premium content
- [ ] Multi-language support
