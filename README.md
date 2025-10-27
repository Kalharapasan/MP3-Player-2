# 🎵 MP3 Player

**MP3 Player** is a simple, stylish, and fully functional **web-based music player** built using **HTML, CSS, and JavaScript (jQuery)**.  
It allows users to play, pause, skip, and manage local songs in an elegant, responsive interface.

---

## ✨ Features

- 🎶 **Play / Pause / Next / Previous** controls  
- 🎧 **Playlist support** with multiple MP3 files  
- 🖼️ **Poster images** for each track  
- 💫 **Smooth animations and transitions**  
- 📱 **Responsive design** — works on desktop and mobile browsers  
- 🪄 Built with **pure front-end technologies** (no backend required)

---

## 🧰 Technologies Used

- **HTML5** — structure and audio elements  
- **CSS3** — design and animations (`Main.css`)  
- **JavaScript (jQuery)** — interactive logic (`jquery-1.10.2.min.js`)  

---

## 🗂️ Project Structure

```
Mp3 Player/
├── Music Player.html           # Main player page
├── Main.css                    # Stylesheet for UI and animations
├── jquery-1.10.2.min.js        # jQuery library
├── Play.png / Pause.png / Next.png / Pre.png   # Control icons
├── Poster1.jpg ... Poster5.jpg # Album/poster images
├── Song1.mp3 ... Song5.mp3     # Sample audio tracks
├── README.md                   # Documentation (this file)
└── .git/                       # Git version control data
```

---

## ▶️ How to Run

1. Download or clone the repository:  
   ```bash
   git clone https://github.com/yourusername/Mp3Player.git
   ```

2. Open **`Music Player.html`** in your favorite browser (Chrome, Edge, or Firefox).  
3. Click **Play ▶️** to start the first track.  
4. Use **Next / Previous** to switch between songs.  

---

## 🎨 Customization

You can easily update the playlist or visuals by modifying the HTML and CSS files:  

### Add a new song
```html
<audio id="song6" src="Song6.mp3"></audio>
```
Then update the play logic in JavaScript to include the new track.

### Change the theme
In `Main.css`, adjust background colors, gradients, or glow effects to fit your design style.

---

## 📸 Example Preview

When opened in the browser, you’ll see:
- A large music control area
- Play/Pause buttons with icons
- Background posters that change per track

---

## 🧾 License

📄 [License](./LICENSE.md): Proprietary – Permission Required

---

