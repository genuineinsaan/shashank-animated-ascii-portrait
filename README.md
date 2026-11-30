# ✨ Shashank's Animated ASCII Portrait

<p align="center">
  An interactive, animated ASCII portrait experience built with HTML, CSS, and JavaScript.
</p>

<p align="center">
  <strong>MADE BY SHASHANK </strong>
</p>

---

## 📌 About the Project

**Shashank's Animated ASCII Portrait** is a creative web project that transforms a portrait into an animated ASCII-art experience.

Instead of displaying a regular photograph, the project recreates the portrait using text characters and brings it to life with cinematic animations and interactive visual effects.

The experience includes natural movements, blinking, breathing effects, eye tracking, cursor interactions, and customizable visual themes.

Built with simple web technologies, this project runs directly in a browser without requiring a backend server.

## ✨ Features

- **Animated ASCII Portrait:** Converts an image into a dynamic ASCII-art representation.
- **Cinematic Reveal:** Displays the portrait with an animated reveal effect.
- **Natural Animations:** Includes breathing, blinking, and subtle hair movement.
- **Eye Tracking:** Creates an interactive eye-following effect.
- **Cursor Interaction:** Adds spotlight and ripple effects around the cursor.
- **Theme Switching:** Switch between available visual themes.
- **PNG Export:** Save the animated portrait as a PNG image.
- **Replay Animation:** Replay the portrait reveal whenever you want.
- **Custom Portrait:** Use your own photograph to create a personalized ASCII portrait.
- **Personalized Watermark:** Includes the signature watermark `MADE BY SHASHANK TAI`.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | Styling, layout and visual effects |
| JavaScript | Animation and interactive functionality |
| HTML Canvas | ASCII rendering and image processing |

## 📂 Project Structure

```text
Shashank-Animated-ASCII-Portrait/
│
├── index.html
├── style.css
├── portrait.js
├── animated-ascii.js
├── my-portrait.js          # Optional personal portrait settings
│
├── tools/
│   └── embed-photo.js
│
├── README.md
├── LICENSE
├── CREDITS.md
└── .gitignore
```

## 🚀 Getting Started

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/shashank-animated-ascii-portrait.git
```

### 2. Open the Project

```bash
cd shashank-animated-ascii-portrait
```

Open the folder in Visual Studio Code.

### 3. Run the Project

You can use the **Live Server** extension in VS Code.

1. Open `index.html`.
2. Right-click anywhere inside the editor.
3. Select **Open with Live Server**.
4. The project will open in your default browser.

No backend setup is required.

## 🎮 Keyboard Controls

| Key | Action |
|---|---|
| `T` | Switch visual theme |
| `S` | Export portrait as PNG |
| `R` | Replay animation |
| `D` | Toggle debug mode |
| `C` | Start calibration |
| `ESC` | Cancel the current action |

## 🖼️ Use Your Own Photograph

You can personalize the project by embedding your own photograph.

### Requirements

- Node.js installed on your computer.
- A portrait photograph in JPG or PNG format.

### Steps

1. Place your photograph inside the project folder.
2. Open the VS Code terminal.
3. Run the following command:

```bash
node tools/embed-photo.js my-photo.jpg
```

4. The script generates `my-portrait.js`.
5. Refresh the webpage to load your personalized portrait.

**Note:** Keep your original portrait private if you do not want it publicly accessible.

## 🎨 Customization

You can personalize different parts of the project:

- **Watermark:** Change the watermark text in `style.css`.
- **Portrait Settings:** Customize the available settings in `portrait.js`.
- **Visual Appearance:** Modify colors, typography, spacing, and effects in `style.css`.
- **Animation:** Explore `animated-ascii.js` to customize animation behavior.

## 🌐 Deploy on GitHub Pages

You can host this project for free using GitHub Pages.

1. Create a new GitHub repository.
2. Push your project files to the repository.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder.
6. Click **Save**.

Your website will be published using a GitHub Pages URL.

## 🔒 Privacy

If you use your own photograph, remember:

- The generated `my-portrait.js` may contain your photograph as Base64 data.
- Do not upload personal photographs or generated portrait files to a public repository unless you are comfortable making them publicly accessible.
- Review your repository files before pushing them to GitHub.

## 🙌 Credits

This project is based on an original ASCII portrait project.

Original creator: **@wtf_shanki**

Instagram: 

Please retain the original credits and license information when sharing or modifying the project.

## 📜 License

See the [LICENSE](LICENSE) file for the applicable license terms.

---

<p align="center">
  Made with ❤️ by <strong>Shashank Tai</strong>
</p>

<p align="center">
  <em>Turning pixels into characters, and characters into motion.</em>
</p>
