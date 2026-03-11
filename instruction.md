# instruction.md

## Project Overview

Build a **simple, modern, responsive website using React.js** for a small local guest house in Sri Lanka called:

**NIPPON Inn Guest House and Restaurant**

This is **not a luxury hotel website** and should **not look complex, heavy, or overly premium**.  
The design must feel:

- clean
- simple
- friendly
- welcoming
- modern
- easy to use

The website should reflect a **small guest house / restaurant business** with a neat and attractive local hospitality style.

---

## Important Content Source Instructions

### 1. Use the Google link provided by the client as the main source

Use this Google listing/share link as the **primary source of truth** for:

- business name
- photos/images
- address
- phone number
- map/location
- opening details
- guest house details
- restaurant details
- available services

**Google link provided by client:**  
`https://share.google/t0F9r50lcrGokH72i`

### 2. Use the images attached to the Google link

The generated website must use the **real images from the Google listing/shared link**.

Use those images for:

- hero banner
- guest house gallery
- room/gallery cards
- restaurant section
- contact/location section

### 3. Do not invent luxury services

Do **not** add large-hotel features unless they are clearly shown in the Google listing.

For example, avoid adding things like:

- spa
- conference hall
- luxury suites
- gym
- swimming pool
- business center
- large event services

Only use the services and facilities that are actually appropriate for a **small guest house and restaurant**.

---

## Main Goal

Create a **simple one-page modern website** with smooth scrolling and a small number of sections.

The website should help visitors quickly:

- understand what the guest house offers
- see images
- check room / stay information
- view restaurant/service details
- find the location on the map
- contact the business easily
- message the guest house through WhatsApp
- access Facebook and Instagram

---

## Tech Stack

Build using:

- **React.js**
- **Vite**
- **Tailwind CSS**
- **React Icons**
- **Framer Motion** for light animations only
- **Google Maps Embed**

---

## Website Style Direction

### Design Style

Use a **simple guest house website design**, not a luxury resort design.

The website should be:

- lightweight
- airy
- clean
- image-focused
- easy to navigate
- modern but minimal

### Visual Feel

Use a warm local hospitality feeling:

- soft white background
- light beige / cream / warm gray accents
- dark readable text
- one gentle accent color such as muted green, earthy brown, or soft orange

### Do Not Make It Look Like

- a 5-star hotel
- a luxury resort
- a corporate website
- a complex booking platform

### Correct Style Reference

Think:

- small modern guest house
- homely stay
- peaceful local accommodation
- simple restaurant / stay service
- clean mobile-friendly local business website

---

## Animation / Interaction Rules

Use only **light, smooth, modern transitions**.

Include:

- smooth scrolling
- fade-in on scroll
- soft hover effects
- image hover zoom
- navbar background change on scroll
- gentle section transitions

Do **not** use:

- heavy parallax
- flashy effects
- too many moving elements
- complex 3D effects
- overloaded animations

The site must remain simple and fast.

---

## Website Structure

Create a **single-page website** with the following sections:

1. Header / Navbar
2. Hero Section
3. About Section
4. Rooms / Stay Section
5. Services / Restaurant Section
6. Gallery Section
7. Location / Map Section
8. Contact Section
9. Footer
10. Floating WhatsApp Button

---

## 1. Header / Navbar

Create a simple sticky navbar.

### Include:

- business name or logo text
- Home
- About
- Rooms
- Services
- Gallery
- Location
- Contact

### Behavior:

- sticky top navbar
- transparent or light at top
- turns solid on scroll
- mobile hamburger menu
- smooth scroll to sections

Keep it clean and minimal.

---

## 2. Hero Section

Create a simple and attractive hero section using **one of the real images from the Google link**.

### Hero must include:

- guest house name
- short welcoming subtitle
- 1 or 2 buttons

### Suggested hero text style:

**NIPPON Inn Guest House and Restaurant**  
_A simple and comfortable stay with local hospitality in Sri Lanka._

### CTA buttons:

- View Rooms
- Contact Us

### Hero design notes:

- use a real property image from the provided Google listing
- add a soft dark overlay if needed for text readability
- keep text simple
- do not use huge marketing words like “luxury”, “world-class”, “premium retreat” unless clearly accurate

---

## 3. About Section

Create a small, simple about section.

### Include:

- short introduction about the guest house
- mention that it is a local place to stay and dine
- mention friendly hospitality
- mention that it is suitable for short stays, travelers, and visitors

### Important:

Do not write a long dramatic history unless it is clearly available in the Google listing.

Keep the text short, friendly, and realistic.

### Example tone:

“NIPPON Inn Guest House and Restaurant offers a simple and comfortable place for guests who are looking for a relaxed stay and convenient dining experience.”

---

## 4. Rooms / Stay Section

Create a section to show available room/stay details.

### Important instruction:

Use only the room/stay details that are actually visible in the client’s Google listing or images.

If full room categories are not clearly available, then:

- show a simple “Stay With Us” section
- use 2–4 simple cards based on available room images/details
- mention basic comfort, cleanliness, convenience, and peaceful stay

### Card content can include:

- room image
- room title
- short description
- basic features if visible

### Example basic room features:

- comfortable rooms
- clean interiors
- private stay
- suitable for solo travelers / couples / families

Do not invent large hotel room categories unless clearly provided.

---

## 5. Services / Restaurant Section

Create a simple section that combines:

- guest house services
- restaurant / food offering

### Only show realistic small-property services

Possible items to include only if supported by listing or images:

- comfortable accommodation
- restaurant / dining
- local food / meals
- parking
- Wi-Fi
- friendly service
- air-conditioned rooms
- attached bathrooms
- family-friendly stay

### Restaurant subsection

Add a neat restaurant block if the business includes food service.

Possible content:

- local meals
- simple dining experience
- casual restaurant atmosphere
- food and refreshments

### Important:

Keep this section simple.  
Do not present it like a fine-dining luxury restaurant.

---

## 6. Gallery Section

Create a simple image gallery using the **real images from the provided Google link**.

### Must use:

- guest house images
- room images
- restaurant images
- exterior/interior images

### Gallery style:

- clean grid layout
- responsive
- hover zoom
- lightbox/modal view when clicked

### Important:

Do not use random stock images if real business photos are available from the Google listing.

---

## 7. Location Section

Create a dedicated location section.

### Include:

- business address from Google listing
- phone number from Google listing
- embedded Google Map
- “Get Directions” button

### Map behavior:

- responsive map embed
- clear placement
- simple layout

This section should help users quickly find the guest house.

---

## 8. Contact Section

Create a clean and simple contact section.

### Include:

- name
- phone
- email if available
- address
- WhatsApp button
- Facebook link
- Instagram link
- simple contact form

### Contact form fields:

- Name
- Phone
- Email
- Message

### Form style:

- simple
- modern
- clean
- no complex booking engine required

If backend is not available, use:

- Formspree
- EmailJS
- or a mock submit action with clear validation

---

## 9. Footer

Create a simple footer.

### Include:

- business name
- short tagline
- quick links
- phone
- address
- social media icons
- copyright

Keep footer minimal and clean.

---

## 10. Floating WhatsApp Button

Add a floating WhatsApp button at the bottom right.

### Requirements:

- visible on all screen sizes
- modern circular button
- simple soft hover/pulse effect
- opens the guest house WhatsApp/chat number

### Important:

Use the **actual phone/WhatsApp number from the Google listing**.  
Do not hardcode a random number.

---

## Content Writing Rules

Use a writing style that is:

- simple
- natural
- friendly
- realistic
- suitable for a local guest house

Avoid words like:

- ultra-luxury
- exclusive premium escape
- elite hospitality
- world-class resort
- grand suite collection

The text should sound honest and suitable for a small Sri Lankan guest house and restaurant.

---

## Responsiveness Requirements

The site must work smoothly on:

- mobile phones
- tablets
- laptops
- desktop screens

### Mobile behavior:

- stacked layout
- mobile menu
- easy tap targets
- readable text
- properly scaled gallery and map
- fixed WhatsApp button

---

## Performance Requirements

Keep the website lightweight and fast.

### Must include:

- optimized images
- lazy loading for gallery images
- reusable React components
- semantic HTML
- accessible buttons and links
- clean code

---

## Dynamic Content Requirement

Do not hardcode all text directly into components.

Create a simple data file such as:

`src/data/guestHouseData.js`

Store:

- business name
- subtitle
- about text
- contact details
- social links
- rooms/stay cards
- services
- gallery images
- map link

This allows easy editing later.

---

## Suggested Folder Structure

```bash
src/
  assets/
  components/
    Navbar.jsx
    Hero.jsx
    AboutSection.jsx
    RoomsSection.jsx
    ServicesSection.jsx
    GallerySection.jsx
    LocationSection.jsx
    ContactSection.jsx
    Footer.jsx
    WhatsAppButton.jsx
  data/
    guestHouseData.js
  pages/
    Home.jsx
  App.jsx
  main.jsx
```
