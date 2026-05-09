# 🦷 Pearl Dental Clinic & Implant Centre — Landing Page

A responsive, production-ready dental clinic website built as a front-end practice project. Covers real-world UI patterns including appointment booking, email integration, WhatsApp API, and multi-branch business presentation.

> **Transparency note:** This project was built using AI-assisted development (Claude + Kimi). I directed the design decisions, reviewed and understood the code, customised the logic, and integrated the third-party services myself.

---

## 🌐 Live Demo

[View Live →](#) *https://dental-clinic-site-omega.vercel.app/*

---

## ✨ Features

- **Responsive Design** — Mobile-first layout, works across all screen sizes
- **Appointment Booking Form** — With client-side validation (name, phone, service, date, branch)
- **EmailJS Integration** — Form submissions trigger real emails to the doctor's inbox without a backend
- **WhatsApp API** — Pre-filled WhatsApp message sent to clinic's number on form submit
- **Success Modal & Toast Notifications** — User feedback on booking actions
- **Multi-branch Support** — 4 clinic locations (Dhankawadi, Kasba Peth, Magarpatta, Mumbai)
- **CSS Custom Properties** — Consistent theming via `:root` variables (teal, gold, cream palette)
- **Google Fonts** — Cormorant Garamond (serif headings) + DM Sans (body)
- **Sticky Navbar** — With smooth scroll to sections
- **Stats Band, Testimonials, Service Cards, Clinic Showcase** — Full marketing page structure

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Markup | HTML5 (semantic) |
| Styling | Vanilla CSS3 (custom properties, grid, flexbox) |
| Scripting | Vanilla JavaScript (ES6+) |
| Email | [EmailJS](https://www.emailjs.com/) (browser SDK v4) |
| Messaging | WhatsApp Business API (deep link) |
| Fonts | Google Fonts |
| Hosting | GitHub Pages / Netlify (static) |

*No frameworks. No build tools. Zero dependencies beyond EmailJS.*

---

## 📂 Project Structure

```
pearl-dental/
├── index.html        # Entire site — HTML, CSS, and JS in one file
└── README.md 
```

---

## ⚙️ Setup & Configuration

### 1. Clone the repo

```bash
git clone https://github.com/your-username/pearl-dental.git
cd pearl-dental
```

### 2. Configure EmailJS (for real email delivery)

1. Create a free account at [emailjs.com](https://www.emailjs.com/)
2. Add an **Email Service** (Gmail works) → copy the **Service ID**
3. Create an **Email Template** → copy the **Template ID**
4. Copy your **Public Key** from Account → API Keys
5. Update the config block in `index.html`:

```js
let CONFIG = {
  serviceId:  "your_service_id",
  templateId: "your_template_id",
  publicKey:  "your_public_key",
  doctorEmail: "doctor@example.com",
  whatsapp:   "91XXXXXXXXXX",   // country code + number, no +
};
```

### 3. Open locally

```bash
# Just open in browser — no server needed
open index.html
```

Or use VS Code's **Live Server** extension.

---

## 💡 What I Learned

Working through this project gave me hands-on exposure to:

- **CSS Grid & Flexbox** for complex responsive layouts (hero, services, branches)
- **CSS Custom Properties** (`--teal`, `--gold`, etc.) for maintainable theming
- **Form UX patterns** — validation feedback, disabled states, loading states
- **Third-party API integration** without a backend (EmailJS SDK, WhatsApp deep links)
- **Modal and toast notification** patterns in vanilla JS
- **Component thinking** — structuring a page into reusable visual sections before learning React
- **Sticky nav + smooth scroll** behaviour

---

## 📄 License

This project is open source under the [MIT License](LICENSE).

---

## 🙏 Acknowledgements

- UI assisted by [Claude (Anthropic)](https://claude.ai) and [Kimi](https://kimi.ai)
- Stock images via [Unsplash](https://unsplash.com) and web sources
- Icons via inline SVG
- Fonts via [Google Fonts](https://fonts.google.com)
