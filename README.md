# PassGen - Password Generator & Manager

A fast, secure password generator with local password storage. Generate strong passwords instantly and keep track of them all in one place.

## Features

🔐 **Instant Password Generation** — Create strong passwords in milliseconds  
⚙️ **Customizable Options** — Length, uppercase, lowercase, numbers, symbols  
📊 **Strength Meter** — Visual indicator of password security  
💾 **Local Storage** — Save passwords with labels (stored in browser)  
📋 **Copy to Clipboard** — One-click password copying  
🗑️ **Delete Anytime** — Remove saved passwords whenever you want  
🔒 **Private & Secure** — All data stays on your device, no servers  
📱 **Fully Responsive** — Works on desktop, tablet, and mobile  

## Installation

Simply clone and open in your browser:

```bash
git clone https://github.com/TheUndeadKnightDev/password-generator.git
cd password-generator
# Open index.html in your browser or serve:
python -m http.server 8000
# Visit http://localhost:8000
```

Or use GitHub Pages after deploying.

## How to Use

### Generate a Password

1. **Adjust Length** — Drag slider from 8 to 64 characters
2. **Select Character Types** — Check/uncheck uppercase, lowercase, numbers, symbols
3. **Click Generate** — Creates a random password
4. **View Strength** — See visual meter (weak/medium/strong)

### Customize Options

- **A-Z** — Include uppercase letters
- **a-z** — Include lowercase letters
- **0-9** — Include numbers
- **!@#$%^&*** — Include symbols

At least one type must be selected.

### Save for Later

1. Generate a password you like
2. Enter a label (e.g., "Gmail", "GitHub", "Bank")
3. Click **Save**
4. Password appears in "Saved Passwords" section

### Manage Saved Passwords

- **Copy** — Copy to clipboard with one click
- **Delete** — Remove from saved list
- **See Date** — View when each was created

---

## Password Strength

Passwords are rated based on:
- Length (8 chars = weak, 12+ = strong)
- Character variety (uppercase + lowercase + numbers + symbols)

**Strong passwords:** 12+ chars with mixed character types

---

## Data Storage

All saved passwords are stored in **browser localStorage**:
- Data persists across browser sessions
- Completely private (no servers involved)
- Clear browser data = passwords deleted
- Different browsers = different password lists

### What Gets Stored

```javascript
{
  id: timestamp,
  label: "Gmail",
  password: "aB3!xKp9mL2@qRs",
  created: "6/17/2026, 2:30:15 PM"
}
```

---

## Project Structure

```
password-generator/
├── index.html        # Single-file application (~400 lines)
└── README.md         # This file
```

---

## Browser Support

Works in all modern browsers:
- Chrome/Chromium 90+
- Firefox 88+
- Safari 14+
- Edge 90+

---

## Security Best Practices

✅ **Use Long Passwords** — 16+ characters are hard to crack  
✅ **Mix Character Types** — Use uppercase, lowercase, numbers, symbols  
✅ **Unique for Each Site** — Don't reuse passwords  
✅ **Update Regularly** — Change passwords every 3-6 months  
✅ **Keep It Private** — Don't share your passwords  
✅ **Use This Tool** — Better than guessing random strings  

---

## Tips

💡 **Generate Multiple** — Generate several and pick your favorite  
💡 **Customize Symbols** — Edit the symbols in the code if you want different ones  
💡 **Memorize Backup** — Remember your most important passwords (email, computer)  
💡 **Export List** — Manually copy saved passwords to a password manager like Bitwarden  
💡 **Clear After Use** — Delete passwords from browser after you've saved them elsewhere  

---

## Common Questions

**Q: Are my passwords safe?**
A: Yes. Everything stays on your device. No data is sent anywhere.

**Q: Can I use these passwords immediately?**
A: Yes. Generate, copy, and paste anywhere (email, social media, banking, etc).

**Q: What if I clear my browser data?**
A: Saved passwords will be deleted. That's why you should save important passwords in a password manager.

**Q: Can I export my passwords?**
A: Yes, manually copy them from the interface or use browser developer tools to access localStorage.

**Q: How strong are these passwords?**
A: Very strong. Random generation makes brute-force attacks practically impossible.

---

## Customization

### Change Default Length

In the HTML, find:

```html
<input type="range" id="lengthSlider" min="8" max="64" value="16">
```

Change `value="16"` to your preferred default.

### Add More Symbols

Find this section and edit:

```javascript
symbols: '!@#$%^&*()_+-=[]{}|;:,.<>?'
```

Add or remove symbols as needed.

### Change UI Colors

Find the CSS and modify:
- `background: #000` — Main color
- `background: #fafafa` — Background color
- `border: 1px solid #e0e0e0` — Border color

---

## Technologies Used

- **HTML5** — Structure
- **CSS3** — Styling
- **Vanilla JavaScript** — Password generation & management
- **localStorage** — Data persistence

---

## Future Ideas

- [ ] Password strength breakdown (what makes it strong)
- [ ] Memorable password mode (words + numbers)
- [ ] Password history with timestamps
- [ ] Import/export passwords
- [ ] Duplicate password detection
- [ ] Master password protection
- [ ] Dark mode
- [ ] Password categories/folders

---

## License

MIT

---

Made with 🔐 by **TheUndeadKnightDev**
