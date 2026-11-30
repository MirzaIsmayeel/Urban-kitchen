# 🍽️ Urban Kitchen Restaurant Website

A modern and responsive restaurant website that does more than display a menu. Customers can browse food, add items to a shopping cart, enter their delivery details, and send the full order to the restaurant on WhatsApp in one tap. They can also reserve a table through a validated form. The website is optimized for desktop and mobile devices to deliver a consistent experience across screen sizes.

> This is a concept project built for my portfolio, not a paid client job.

## 🌐 Live Demo

Live Website: [https://mirzaismayeel.github.io/Urban-kitchen/]

## ✨ Features

1. Fully responsive design
2. 🍽️ Interactive food menu with 27 items across 8 categories
3. 🛒 Shopping cart
4. ➕ Increase and decrease item quantity
5. 🗑️ Remove items from the cart
6. 🔄 Menu buttons stay in sync with the cart ("Add to Cart" / "Added to Cart")
7. 🚚 Delivery charges calculated by delivery area
8. 📝 Customer details form
9. 💬 WhatsApp order integration with a formatted order message
10. 📅 Table reservation form with field validation and a confirmation popup
11. 💾 Cart data saved using Local Storage

## 🎯 Problem Solved

Many small restaurant websites are just a menu and a phone number. To order, customers have to call, and during busy hours nobody picks up. Orders get repeated, misheard, or lost, and the restaurant never knows about the missed ones.

This project solves that by letting customers build their order online and send it as a clear, written message that the restaurant can read and confirm.

## 💡 Solution

This website was designed and developed from scratch using only HTML, CSS, and Vanilla JavaScript, without any frameworks.

The solution includes:

1. A menu built from JavaScript data, so adding a dish means adding one entry.
2. A shopping cart with real-time quantity, subtotal, and total updates.
3. Delivery charges added to the total based on the selected area.
4. A customer details form that builds a formatted WhatsApp order message.
5. A table reservation form that validates name, phone, date, time, and guest count before submitting.
6. One source of truth for the cart, so the checkout and menu buttons always match.
7. Self-hosted fonts and compressed images for faster loading.
8. SEO-friendly structure with accessibility improvements.

## 🚀 Impact

This solution is designed to help restaurant businesses by:

1. Reducing missed orders caused by unanswered phone calls.
2. Giving staff written orders instead of misheard ones.
3. Saving staff time spent taking orders by phone.
4. Receiving table requests with complete, validated details.
5. Letting customers see prices and their total before ordering.
6. Providing a professional online presence.
7. Creating a foundation for future online ordering features.

> These are expected benefits of the design, not measured results from a live restaurant.

## 🏆 Technical Highlights

1. Built with semantic HTML5.
2. Modern CSS using Flexbox and Grid.
3. Vanilla JavaScript (no frameworks).
4. Local Storage powered shopping cart.
5. Dynamic menu and checkout card rendering with `createElement`.
6. State synchronization: the cart array is the single source of truth, and the screen is redrawn from it.
7. Form validation with clear per-field error messages.
8. WhatsApp click-to-chat (`wa.me`) integration.

## 📊 Lighthouse Results

Tested on the live site:

|                |   Mobile  | Desktop |
|----------------|-----------|---------|
| Performance    |    83     |   99    |
| Accessibility  |    96     |   96    |
| Best Practices |    100    |   100   |
| SEO            |    100    |   100   |

Image optimization reduced estimated image savings from 411 KiB to 148 KiB. Mobile performance is the main area left to improve.

## 🖼️ Screenshots

### Home Page
![Home Page](assets/Screenshorts/UrbanKitchenhome.png)

### Menu Section
![Menu Section](assets/Screenshorts/urbanmenu.png)

### Shopping Cart
![Shopping Cart](assets/Screenshorts/urbanshopigcart.png)

### Customer Details and Delivery Charges
![Customer Details](assets/Screenshorts/Urbancustomerdetails.png)

### WhatsApp Order Message
![WhatsApp Cash on Delivery Order Message](assets/Screenshorts/urbancashondelivery.png)
![WhatsApp Pick Up Order Message](assets/Screenshorts/urbanpickup.png)

### Table Reservation
![Table Reservation](assets/Screenshorts/reservetable.png)

### Mobile View
![Mobile View](assets/Screenshorts/mobileprieview.png)

## 🛠️ Technologies Used

* HTML5
* CSS3
* JavaScript (ES6)
* Local Storage
* WhatsApp click-to-chat

## 🎨 Design System

* Fonts: Space Grotesk and General Sans (self-hosted)
* Colors: `#FAFAFA` background, `#221300` dark, `#EAB308` accent

## 📂 Project Structure

```
urban-kitchen/
├── assets/
     ├────Fonts 
     ├────Icon-SVG
     ├────Images
     ├────Logo
     ├────Menu-Items
     ├────Screenshorts 
     ├────Testimonials 
     ├────Top-dishies 
├── CSS/
     ├────Style.css
     ├────Style2.css 
├── JavaScript/
    ├────Index.js 
├── favicon.icon/
├── index.html
├── README.md
└── .gitignore
```

## 🚀 Getting Started

1. Clone the repository.
2. Open the project folder.
3. Open `index.html` in your browser.

No installation or build tools are required.

## 👨‍💻 Author

Mirza Ismayeel

GitHub: https://github.com/MirzaIsmayeel

## 📄 License

This project is licensed under the MIT License.
