# 🤝 Turnerworks API Helper

**help-each-other-out mode**

A single-file HTML/JS UI for interacting with the Turnerworks API. Built to support the [coming-out-swinging](https://github.com/turnerworks/coming-out-swinging) manifesto and movement.

## 🎯 What This Is

This is a lightweight, self-contained web interface that:

- Posts user input to a Turnerworks API endpoint
- Accepts three parameters: `prompt_id`, `user_text`, and `mode`
- Displays the helper agent's response
- Runs entirely in the browser - no build process required
- Can be hosted on GitHub Pages, CodePen, or any static hosting

## 🚀 Quick Start

### Option 1: CodePen

View and fork the live demo on CodePen:

**[View on CodePen →](https://codepen.io/lozturner/pen/jErOBBY)**

### Option 2: Local File

1. Download `index.html` from this repository
2. Open it in any modern web browser
3. That's it! No dependencies, no installation.

### Option 3: GitHub Pages

1. Fork this repository
2. Enable GitHub Pages in Settings → Pages
3. Select the `main` branch as source
4. Your helper will be live at `https://yourusername.github.io/turnerworks-api-helper`

## 📖 How It Works

### The API Contract

The UI posts to this endpoint structure:

```
POST https://api.turnerworks.local/help-each-other-out
Content-Type: application/json

{
  "prompt_id": "prompt_001",
  "user_text": "Your message here",
  "mode": "help-each-other-out"
}
```

### Modes Available

- **help-each-other-out** (default): Friendly, collaborative assistance
- **debug**: Technical troubleshooting mode
- **verbose**: Detailed explanations and context

### Backend Setup

The current implementation includes a **simulated response** for demo purposes. To connect to a real backend:

1. Replace the placeholder endpoint URL in the JavaScript
2. Set up your backend to receive the POST request
3. Return JSON in this format:

```json
{
  "status": "success",
  "reply": "The helper agent's response text goes here"
}
```

### Integration Options

**n8n Workflow:**
- Create a webhook node as your API endpoint
- Process the incoming `prompt_id`, `user_text`, and `mode`
- Connect to your LLM (OpenAI, Anthropic, local model)
- Return the formatted response

**Custom Backend:**
- Node.js + Express
- Python + Flask/FastAPI
- Any language that can handle HTTP POST and JSON

**Cloudflare Workers:**
- Deploy as an edge function
- Minimal latency, global distribution
- Free tier available

## 🎨 Customization

### Change the Endpoint

Edit line ~247 in `index.html`:

```javascript
const response = await fetch('https://your-actual-endpoint.com/api', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(formData)
});
```

### Modify Styling

All styles are embedded in the `<style>` section. The design uses:

- Gradient purple background (`#667eea` to `#764ba2`)
- Gold accent color (`#ffd700`)
- Glassmorphism effects with `backdrop-filter`
- Smooth animations and transitions

### Add New Modes

In the `<select>` dropdown (~line 179), add new options:

### Use Official Turnerworks CSS

All Turnerworks projects share a unified stylesheet. Instead of embedding styles, you can link to the official CSS:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/turnerworks/coming-out-swinging@main/turnerworks-style.css">
```

This ensures consistent branding across all Turner Works projects and automatically includes:
- Purple gradient background (#667eea to #764ba2)
- Gold accent color (#ffd700)
- Glassmorphism effects
- Form styling
- Button animations
- Responsive design

The stylesheet is hosted on jsDelivr CDN for fast global delivery.

```html
<option value="your-new-mode">Your New Mode</option>
```

## 🔗 Related Projects

- **[coming-out-swinging](https://github.com/turnerworks/coming-out-swinging)**: The main manifesto and web app prototype
- Part of the Turner Works ecosystem for AI-powered autonomy and accessibility

## 🥊 The Movement

This tool is part of a larger vision:

> **THE LOOP:**
> - If I can see it, I can have it
> - If I can articulate it, my bots can make it
> - If my bots can make it, I can use it
> - REPEAT UNTIL FURTHER NOTICE

Putting neurodivergent and disabled people at the centre. Taking back control of our data. Using AI to reclaim autonomy.

## 📝 License

MIT License - feel free to use, modify, and distribute.

## 🙌 Contributing

This is an open project. Contributions welcome:

- Submit issues for bugs or feature requests
- Fork and submit PRs for improvements
- Share your implementations and use cases

## 💬 Connect

- GitHub: [@turnerworks](https://github.com/turnerworks)
- Built with defiance and determination

---

**© 2025 Turner Works | No more hiding. Coming out swinging. 🥊**
