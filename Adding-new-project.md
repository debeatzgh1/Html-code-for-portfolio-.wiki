# 🧩 How to Add New Projects

You can showcase more projects by adding new blocks inside `.project-grid`.

---

## ✨ Step-by-Step

1. Open `index.html`
2. Scroll to the `.project-grid` section
3. Duplicate one of the existing `.project-card` blocks:

```html
<div class="project-card">
  <img src="YOUR_IMAGE_URL" alt="New Project" />
  <h3>Your Project Title</h3>
  <div class="card-buttons">
    <a href="YOUR_GITHUB_LINK" target="_blank" class="card-btn">GitHub</a>
    <a href="YOUR_LIVE_LINK" target="_blank" class="card-btn live">Live Preview</a>
  </div>
</div>
