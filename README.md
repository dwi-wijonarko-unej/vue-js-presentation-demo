# 🎯 Vue.js Presentation Demo

[![Vue](https://img.shields.io/badge/Vue.js-3.4+-42b983?style=flat-square&logo=vue.js)](https://vuejs.org/)
[![Vite](https://img.shields.io/badge/Vite-5.0+-646CFF?style=flat-square&logo=vite)](https://vitejs.dev/)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

Presentasi interaktif Vue.js untuk pembelajaran fitur-fitur inti Vue.js dengan demo praktik langsung.

## ✨ Fitur

- 🎨 **21 Slide Interaktif** dengan demo langsung
- 📝 **Syntax Lengkap** untuk setiap konsep Vue.js
- 🎯 **Navigasi Keyboard** (Arrow keys + Spacebar)
- 📱 **Responsive Design** untuk semua ukuran layar
- 🚀 **Vue 3 + Vite** setup modern
- 💻 **Praktik Langsung** - Setiap slide bisa dicoba

## 📚 Materi yang Dicakup

1. **Reactivity** - v-model dan data binding
2. **Computed Properties** - Data turunan otomatis
3. **Methods** - Fungsi yang dipanggil manual
4. **Watchers** - Memantau perubahan data
5. **Event Handling** - Click, keyboard, mouse events
6. **Component** - Komposisi komponen Vue
7. **Custom Directives** - Directive kustom
8. **Canvas** - Drawing dengan Vue.js
9. **Animations** - Transisi dan animasi
10. **HTTP Requests** - Axios dan API calls

## 🚀 Quick Start

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

```bash
# Clone repository
git clone https://github.com/dwi-wijonarko-unej/vue-js-presentation-demo.git

# Navigate to project
cd vue-js-presentation-demo

# Install dependencies
npm install

# Run development server
npm run dev
```

### Build for Production

```bash
# Build for production
npm run build

# Preview production build
npm run preview
```

## 🎓 Penggunaan

### Untuk Presentasi:

- Gunakan tombol navigasi Previous/Next
- Keyboard shortcuts: `←` `→` atau `Space`
- Klik indikator slide untuk langsung ke slide tertentu

### Untuk Pembelajaran:

- Setiap slide memiliki demo interaktif yang bisa dicoba
- Syntax lengkap tersedia untuk referensi
- Output langsung terlihat untuk praktik

## 📁 Struktur Project

```
vue-js-presentation-demo/
├── src/
│   ├── slides/          # 21 slide komponen
│   │   ├── Slide01_Judul.vue
│   │   ├── Slide02_Tujuan.vue
│   │   ├── Slide03_GambaranUmum.vue
│   │   ├── Slide4_ComputedProperty.vue
│   │   ├── Slide5_ComputedNilai.vue
│   │   ├── Slide6_MethodsProperty.vue
│   │   ├── Slide7_MethodsHitung.vue
│   │   ├── Slide8_ComputedVsMethods.vue
│   │   ├── Slide9_Watcher.vue
│   │   ├── Slide10_WatcherPencarian.vue
│   │   ├── Slide11_FormatTeks.vue
│   │   ├── Slide12_EventHandling.vue
│   │   ├── Slide13_EventKeyboard.vue
│   │   ├── Slide14_ParentComponent.vue
│   │   ├── Slide14_HeaderKomponen.vue
│   │   ├── Slide15_ComponentSederhana.vue
│   │   ├── Slide16_CustomDirective.vue
│   │   ├── Slide17_Canvas.vue
│   │   ├── Slide18_Animasi.vue
│   │   ├── Slide19_SimulasiDatabase.vue
│   │   ├── Slide20_Axios.vue
│   │   └── Slide21_Ringkasan.vue
│   ├── App.vue          # Main component
│   └── main.js          # Entry point
├── .github/             # GitHub templates
├── index.html           # HTML template
├── package.json         # Dependencies
├── vite.config.js       # Vite configuration
├── .gitignore           # Git ignore rules
├── LICENSE              # MIT License
└── README.md            # Documentation
```

## 🎨 Fitur Teknis

### Vue.js 3 Features:

- ✅ **Composition API & Options API**
- ✅ **Reactivity System**
- ✅ **Computed Properties**
- ✅ **Methods**
- ✅ **Watchers**
- ✅ **Event Handling**
- ✅ **Component Composition**
- ✅ **Custom Directives**
- ✅ **Canvas Integration**
- ✅ **Transitions & Animations**
- ✅ **Async Operations**
- ✅ **HTTP Requests**

### UI/UX Features:

- 🎨 **Modern Design** dengan gradient background
- 📱 **Responsive Design** untuk semua ukuran layar
- ⌨️ **Keyboard Navigation** untuk presentasi yang smooth
- 🔄 **Dynamic Component Loading** untuk performa optimal
- 🎯 **Slide Indicators** untuk navigasi cepat
- 📊 **Progress Indicator** menunjukkan posisi slide

## 🛠️ Tech Stack

- **Vue 3.4+** - Framework JavaScript
- **Vite 5.0+** - Build tool dan dev server
- **Vanilla CSS** - Styling tanpa framework

## 🐛 Troubleshooting

### Port 3000 sudah digunakan?

Edit `vite.config.js` dan ubah port number:

```javascript
server: {
  port: 3001; // atau port lain yang tersedia
}
```

### Dependencies tidak terinstall?

Hapus folder `node_modules` dan `package-lock.json`, lalu jalankan:

```bash
npm install
```

### Space keyboard issue di input fields?

Sudah diperbaiki! Keyboard navigation tidak akan mengganggu saat mengetik di input fields.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍🏫 Credits

Dibuat untuk materi **Pemrograman Berbasis Web** - Universitas Jember

Author: [Dwi Wijonarko](https://github.com/dwi-wijonarko-unej)

## 🙏 Acknowledgments

- Vue.js team untuk framework yang amazing
- Vite team untuk build tool yang cepat
- Universitas Jember untuk dukungan pembelajaran

---

**Made with ❤️ using Vue.js**

**[⬆ Back to Top](#-vuejs-presentation-demo)**
