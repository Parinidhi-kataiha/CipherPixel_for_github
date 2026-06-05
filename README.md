# 🔐 CipherPixel - Complete Code Documentation

## Complete Project Explanation - Every Function, Every Module

---

# 📁 Project Structure Overview

```
CipherPixel/
├── src/
│   ├── main.jsx              ← Entry Point
│   ├── App.jsx              ← Main Router
│   ├── index.css            ← Global Styles
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── Footer.jsx
│   │   ├── HeroSection.jsx
│   │   ├── AboutSection.jsx
│   │   ├── FeaturesSection.jsx
│   │   ├── HowItWorks.jsx
│   │   ├── EmbedForm.jsx     ← CORE: Encode Logic
│   │   ├── ExtractForm.jsx   ← CORE: Decode Logic
│   │   └── MessageAssistant.jsx
│   └── pages/
│       ├── Home.jsx
│       ├── Embed.jsx
│       ├── Extract.jsx
│       └── NotFound.jsx
├── public/                   ← Static Assets
├── package.json
├── vite.config.js
└── eslint.config.js
```

---

# 🔑 SECTION 1: Entry Point - main.jsx

## File: `src/main.jsx`

```javascript
// filepath: src/main.jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App.jsx';
import './index.css';
import { BrowserRouter } from 'react-router-dom';

ReactDOM.createRoot(document.getElementById('root')).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>
);
```

### Explanation:

| Line | Code | Purpose |
|------|------|---------|
| 1 | `import React from 'react'` | Import React library |
| 2 | `import ReactDOM from 'react-dom/client'` | Import ReactDOM for rendering |
| 3 | `import App from './App.jsx'` | Import main App component |
| 4 | `import './index.css'` | Import global CSS styles |
| 5 | `import { BrowserRouter } from 'react-router-dom'` | Import routing wrapper |
| 7 | `ReactDOM.createRoot()` | Create React root in DOM |
| 8 | `document.getElementById('root')` | Target HTML element with id="root" |
| 9-12 | `<BrowserRouter><App /></BrowserRouter>` | Wrap app with router for navigation |

### How It Works:
1. HTML page loads → finds `<div id="root">`
2. React mounts the App component inside BrowserRouter
3. BrowserRouter enables client-side routing throughout the app

---

# 🧭 SECTION 2: Main App & Routing - App.jsx

## File: `src/App.jsx`

```javascript
// filepath: src/App.jsx
import { Routes, Route } from 'react-router-dom';
import Navbar from './components/Navbar';
import Footer from './components/Footer';
import Home from './pages/Home';
import Embed from './pages/Embed';
import Extract from './pages/Extract';
import NotFound from './pages/NotFound';

function App() {
  return (
    <div className="flex flex-col min-h-screen">
      <Navbar />
      <main className="flex-grow">
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/embed" element={<Embed />} />
          <Route path="/extract" element={<Extract />} />
          <Route path="*" element={<NotFound />} />
        </Routes>
      </main>
      <Footer />
    </div>
  );
}

export default App;
```

### Component Breakdown:

| Import | Source | Purpose |
|--------|--------|---------|
| `Routes, Route` | react-router-dom | Define page routes |
| `Navbar` | ./components/Navbar | Top navigation bar |
| `Footer` | ./components/Footer | Bottom footer |
| `Home` | ./pages/Home | Landing page |
| `Embed` | ./pages/Embed | Encode page |
| `Extract` | ./pages/Extract | Decode page |
| `NotFound` | ./pages/NotFound | 404 page |

### Route Configuration:

| Path | Component | URL Example |
|------|-----------|-------------|
| `/` | Home | `http://site.com/` |
| `/embed` | Embed | `http://site.com/embed` |
| `/extract` | Extract | `http://site.com/extract` |
| `*` | NotFound | Any unknown URL |

### Layout Structure:
```
┌────────────────────────────────────┐
│           NAVBAR                   │
├────────────────────────────────────┤
│                                    │
│           MAIN CONTENT             │
│         (Routes render here)       │
│                                    │
├────────────────────────────────────┤
│           FOOTER                   │
└────────────────────────────────────┘
```

---

# 🔧 SECTION 3: Core Steganography - EmbedForm.jsx

## File: `src/components/EmbedForm.jsx`

This is the **HEART** of the encoding functionality.

### Complete Code:

```javascript
// filepath: src/components/EmbedForm.jsx
import { useState, useRef } from 'react';

function EmbedForm() {
  // ─────────────────────────────────────────────
  // STATE VARIABLES
  // ─────────────────────────────────────────────
  const [image, setImage] = useState(null);           // Uploaded file
  const [message, setMessage] = useState('');         // Secret message
  const [output, setOutput] = useState(null);         // Result image
  const [imagePreview, setImagePreview] = useState(null); // Preview URL
  const canvasRef = useRef();                         // Hidden canvas

  // ─────────────────────────────────────────────
  // FUNCTION: handleImageUpload
  // ─────────────────────────────────────────────
  const handleImageUpload = (e) => {
    const file = e.target.files[0];
    if (file) {
      setImage(file);
      setImagePreview(URL.createObjectURL(file));
    }
  };

  // ─────────────────────────────────────────────
  // FUNCTION: hideMessageInImage (LSB Algorithm)
  // ─────────────────────────────────────────────
  function hideMessageInImage(imageData, message) {
    let imgData = imageData.data;        // Pixel array
    let msg = message + '\0';             // Add null terminator
    let msgLen = msg.length;
    let msgIndex = 0;

    // Loop through every 8 pixels (1 character = 8 bits)
    for (let i = 0; i < imgData.length; i += 8) {
      if (msgIndex < msgLen) {
        let charCode = msg.charCodeAt(msgIndex);
        
        // Embed each bit into LSB of 8 consecutive pixels
        for (let bit = 0; bit < 8; bit++) {
          // Clear last bit, then OR with message bit
          imgData[i + bit] = (imgData[i + bit] & 0xFE) | ((charCode >> (7 - bit)) & 1);
        }
        msgIndex++;
      } else {
        break;
      }
    }

    return imageData;
  }

  // ─────────────────────────────────────────────
  // FUNCTION: handleEmbed (Main Process)
  // ─────────────────────────────────────────────
  const handleEmbed = () => {
    if (!image || !message) return;

    const reader = new FileReader();
    reader.onload = function (event) {
      const img = new Image();
      img.onload = function () {
        const canvas = canvasRef.current;
        canvas.width = img.width;
        canvas.height = img.height;
        const ctx = canvas.getContext('2d');
        ctx.drawImage(img, 0, 0);

        // Get pixel data
        let imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
        
        // Hide message in pixels
        let newImageData = hideMessageInImage(imageData, message);
        
        // Put modified data back
        ctx.putImageData(newImageData, 0, 0);

        // Convert canvas to image URL
        const resultUrl = canvas.toDataURL();
        setOutput(resultUrl);
        alert('Message embedded successfully!');
      };
      img.src = event.target.result;
    };
    reader.readAsDataURL(image);
  };

  // ─────────────────────────────────────────────
  // RENDER: UI Components
  // ─────────────────────────────────────────────
  return (
    <div className="max-w-xl mx-auto bg-gray-50 p-6 rounded-lg shadow-md">
      {/* Image Upload Button */}
      <label className="bg-blue-500 text-white px-4 py-2 rounded cursor-pointer hover:bg-blue-600 inline-block mb-4">
        Choose Image
        <input type="file" accept="image/*" onChange={handleImageUpload} className="hidden" />
      </label>

      {/* Image Preview */}
      {imagePreview && (
        <div className="mb-4">
          <p className="text-sm text-gray-700 mb-1">Image Preview:</p>
          <img src={imagePreview} alt="Selected Preview" className="max-w-full h-auto rounded shadow" />
        </div>
      )}

      {/* Message Input */}
      <textarea
        className="w-full p-3 rounded border mb-4"
        rows="4"
        placeholder="Enter your secret message..."
        value={message}
        onChange={(e) => setMessage(e.target.value)}
      />

      {/* Embed Button */}
      <button
        onClick={handleEmbed}
        className="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700 transition"
      >
        Embed Message
      </button>

      {/* Hidden Canvas for Processing */}
      <canvas ref={canvasRef} style={{ display: 'none' }} />

      {/* Output Image & Download */}
      {output && (
        <div className="mt-6 text-center">
          <p className="text-sm text-gray-600 mb-2">Embedded Image:</p>
          <img src={output} alt="Embedded Result" className="max-w-full rounded mb-4" />
          <a
            href={output}
            download="stego-image.png"
            className="inline-block bg-green-600 hover:bg-green-700 text-white px-4 py-2 rounded transition"
          >
            Download Image
          </a>
        </div>
      )}
    </div>
  );
}

export default EmbedForm;
```

### Detailed Function Explanation:

#### 1. `handleImageUpload(e)` 
| Aspect | Details |
|--------|---------|
| **Purpose** | Handle file input change |
| **Input** | Event object from file input |
| **Process** | Get file → Set state → Create preview URL |
| **Key Function** | `URL.createObjectURL(file)` creates temporary URL for preview |

#### 2. `hideMessageInImage(imageData, message)` - THE CORE ALGORITHM
| Aspect | Details |
|--------|---------|
| **Purpose** | Embed message into image pixels using LSB |
| **Input** | ImageData object, secret message string |
| **Output** | Modified ImageData with hidden message |

**Step-by-Step Algorithm:**

```
Step 1: Add null terminator
        message + '\0' → "HELLO\0"

Step 2: Loop through message characters
        H = 72 = 01001000 (binary)
        E = 69 = 01000101
        L = 76 = 01001100
        ...

Step 3: For each character (8 bits):
        - Take 8 consecutive pixels
        - Replace each pixel's last bit (LSB) with message bit
        
Step 4: Bit Manipulation Formula:
        imgData[i + bit] = (imgData[i + bit] & 0xFE) | ((charCode >> (7 - bit)) & 1)
        
        Breakdown:
        - imgData[i + bit] & 0xFE  → Clear last bit (keep first 7 bits)
        - (charCode >> (7 - bit)) & 1  → Extract specific bit from character
        - | (OR) → Combine to get new byte
```

**Example:**
```
Original Pixel Value: 255 (binary: 11111111)
Message Bit: 0
Result: 254 (binary: 11111110) ← Last bit changed from 1 to 0

Original Pixel Value: 128 (binary: 10000000)  
Message Bit: 1
Result: 129 (binary: 10000001) ← Last bit changed from 0 to 1
```

#### 3. `handleEmbed()` - Main Process Flow
| Step | Action |
|------|--------|
| 1 | Check if image and message exist |
| 2 | `FileReader` reads image as data URL |
| 3 | Create `Image` object from data |
| 4 | Draw image on hidden canvas |
| 5 | `ctx.getImageData()` gets pixel array |
| 6 | Call `hideMessageInImage()` to embed |
| 7 | `ctx.putImageData()` writes modified pixels |
| 8 | `canvas.toDataURL()` converts to image |
| 9 | Set output state for display/download |

---

# 🔓 SECTION 4: Core Steganography - ExtractForm.jsx

## File: `src/components/ExtractForm.jsx`

This is the **DECODING** functionality - reverse of EmbedForm.

### Complete Code:

```javascript
// filepath: src/components/ExtractForm.jsx
import { useState, useRef } from 'react';

function ExtractForm() {
  // ─────────────────────────────────────────────
  // STATE VARIABLES
  // ─────────────────────────────────────────────
  const [image, setImage] = useState(null);
  const [imagePreview, setImagePreview] = useState(null);
  const [message, setMessage] = useState('');
  const canvasRef = useRef();

  // ─────────────────────────────────────────────
  // FUNCTION: handleImageUpload
  // ─────────────────────────────────────────────
  const handleImageUpload = (e) => {
    const file = e.target.files[0];
    if (file) {
      setImage(file);
      setImagePreview(URL.createObjectURL(file));
      setMessage('');  // Clear previous message
    }
  };

  // ─────────────────────────────────────────────
  // FUNCTION: handleExtract
  // ─────────────────────────────────────────────
  const handleExtract = () => {
    if (!image) return;

    const reader = new FileReader();
    reader.onload = function (event) {
      const img = new Image();
      img.onload = function () {
        const canvas = canvasRef.current;
        canvas.width = img.width;
        canvas.height = img.height;
        const ctx = canvas.getContext('2d');
        ctx.drawImage(img, 0, 0);

        const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
        const extracted = extractMessageFromImage(imageData);
        setMessage(extracted);
      };
      img.src = event.target.result;
    };
    reader.readAsDataURL(image);
  };

  // ─────────────────────────────────────────────
  // FUNCTION: handleClearAll
  // ─────────────────────────────────────────────
  const handleClearAll = () => {
    setImage(null);
    setImagePreview(null);
    setMessage('');
  };

  // ─────────────────────────────────────────────
  // FUNCTION: extractMessageFromImage (Reverse LSB)
  // ─────────────────────────────────────────────
  function extractMessageFromImage(imageData) {
    let imgData = imageData.data;
    let extractedMessage = '';
    let charCode = 0;

    // Read 8 pixels at a time to reconstruct 1 character
    for (let i = 0; i < imgData.length; i += 8) {
      // Extract 8 bits from 8 pixels
      charCode = ((imgData[i] & 0x01) << 7) |     // Bit 7
                 ((imgData[i + 1] & 0x01) << 6) | // Bit 6
                 ((imgData[i + 2] & 0x01) << 5) | // Bit 5
                 ((imgData[i + 3] & 0x01) << 4) | // Bit 4
                 ((imgData[i + 4] & 0x01) << 3) | // Bit 3
                 ((imgData[i + 5] & 0x01) << 2) | // Bit 2
                 ((imgData[i + 6] & 0x01) << 1) | // Bit 1
                 (imgData[i + 7] & 0x01);         // Bit 0

      // Check for null terminator (end of message)
      if (charCode === 0) break;

      // Convert ASCII to character and add to message
      extractedMessage += String.fromCharCode(charCode);
    }

    return extractedMessage;
  }

  // ─────────────────────────────────────────────
  // RENDER: UI Components
  // ─────────────────────────────────────────────
  return (
    <div className="max-w-xl mx-auto bg-gray-50 p-6 rounded-lg shadow-md">
      {/* Image Upload */}
      <div className="mb-4">
        <label className="bg-blue-500 text-white px-4 py-2 rounded cursor-pointer hover:bg-blue-600 inline-block">
          Choose Image
          <input type="file" accept="image/*" onChange={handleImageUpload} className="hidden" />
        </label>
      </div>

      {/* Image Preview */}
      {imagePreview && (
        <div className="mb-4">
          <p className="text-sm text-gray-700 mb-1">Selected Image:</p>
          <img src={imagePreview} alt="Selected Preview" className="max-w-full h-auto rounded shadow" />
        </div>
      )}

      {/* Extract Button */}
      <div className="mb-4">
        <button
          onClick={handleExtract}
          className="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700 transition w-full sm:w-auto"
        >
          Extract Message
        </button>
      </div>

      {/* Clear Button */}
      <div className="mb-4">
        <button
          onClick={handleClearAll}
          className="bg-red-500 text-white px-4 py-2 rounded hover:bg-red-600 transition w-full sm:w-auto"
        >
          Clear All
        </button>
      </div>

      {/* Hidden Canvas */}
      <canvas ref={canvasRef} style={{ display: 'none' }} />

      {/* Extracted Message Display */}
      {message && (
        <div className="bg-white p-4 rounded shadow">
          <p className="text-gray-700 font-medium">Decoded Message:</p>
          <p className="text-blue-700 mt-2 break-words">{message}</p>
        </div>
      )}
    </div>
  );
}

export default ExtractForm;
```

### Function Breakdown:

#### 1. `extractMessageFromImage(imageData)` - Reverse Algorithm
| Step | Action |
|------|--------|
| 1 | Loop through pixel data in steps of 8 |
| 2 | Extract LSB from each of 8 pixels |
| 3 | Combine bits to form ASCII character |
| 4 | Check if character is null (`\0`) |
| 5 | If null → stop (message ended) |
| 6 | If not null → add to message string |
| 7 | Return complete message |

**Bit Extraction Formula:**
```javascript
charCode = ((imgData[i] & 0x01) << 7) |
           ((imgData[i + 1] & 0x01) << 6) |
           ((imgData[i + 2] & 0x01) << 5) |
           // ... continue for 8 bits
           (imgData[i + 7] & 0x01);
```

**Example:**
```
Pixel 1: 254 (binary: 11111110) → LSB = 0
Pixel 2: 255 (binary: 11111111) → LSB = 1
Pixel 3: 254 (binary: 11111110) → LSB = 0
Pixel 4: 255 (binary: 11111111) → LSB = 1
Pixel 5: 254 (binary: 11111110) → LSB = 0
Pixel 6: 255 (binary: 11111111) → LSB = 1
Pixel 7: 254 (binary: 11111110) → LSB = 0
Pixel 8: 255 (binary: 11111111) → LSB = 1

Combined: 01010101 = 85 = 'U' (example)
```

---

# 🧭 SECTION 5: Navigation - Navbar.jsx

## File: `src/components/Navbar.jsx`

```javascript
// filepath: src/components/Navbar.jsx
import { FaSignInAlt } from 'react-icons/fa';
import { PiSignInBold } from 'react-icons/pi';
import { SlBookOpen } from 'react-icons/sl';
import { Link, NavLink } from 'react-router-dom';

function Navbar() {
  return (
    <nav className="bg-black shadow-md sticky top-0 z-50 h-14">
      <div className="container mx-auto px-4 py-3 flex items-center justify-between">
        {/* Logo */}
        <Link to="/" className="text-xl font-bold text-white flex items-center">
          <img src="/logo2.jpg" alt="Logo" className="mr-2 w-8 h-8 rounded-full" />
          Cipher Pixel
        </Link>

        {/* Navigation Links */}
        <div className="flex gap-8">
          <div className="space-x-4 py-1 text-[18px]">
            <NavLink
              to="/"
              className={({ isActive }) =>
                isActive
                  ? 'text-blue-500 font-semibold pb-2.5 border-b-4 border-purple-500'
                  : 'text-gray-100'
              }
            >
              Home
            </NavLink>
            <NavLink
              to="/embed"
              className={({ isActive }) =>
                isActive
                  ? 'text-blue-500 font-semibold pb-2.5 border-b-4 border-purple-500'
                  : 'text-gray-100'
              }
            >
              Embed
            </NavLink>
            <NavLink
              to="/extract"
              className={({ isActive }) =>
                isActive
                  ? 'text-blue-500 font-semibold pb-2.5 border-b-4 border-purple-500'
                  : 'text-gray-100'
              }
            >
              Extract
            </NavLink>
          </div>
        </div>
      </div>
    </nav>
  );
}

export default Navbar;
```

### Key Features:

| Feature | Implementation |
|---------|----------------|
| **Sticky** | `sticky top-0` - stays at top when scrolling |
| **Active State** | `NavLink` provides `isActive` prop for styling |
| **Logo** | Image + text, links to home |
| **Styling** | Black background, white text, blue active indicator |

---

# 📄 SECTION 6: Footer - Footer.jsx

## File: `src/components/Footer.jsx`

```javascript
// filepath: src/components/Footer.jsx
import { FaFacebook, FaLinkedin, FaTwitter, FaYoutube } from "react-icons/fa";

function Footer() {
  return (
    <footer className="bg-gray-900 text-white py-8">
      <div className="container mx-auto px-4">
        {/* About Section */}
        <div className="flex justify-between items-center border-b-2 pb-6 mb-6">
          <h1 className="font-bold text-2xl">Cipher Pixel</h1>
          <div className="flex gap-10">
            <ul className="flex gap-6 text-[16px]">
              <li className="hover:text-blue-300 cursor-pointer">About Us</li>
              <li className="hover:text-blue-300 cursor-pointer">Features</li>
              <li className="hover:text-blue-300 cursor-pointer">Contact Us</li>
            </ul>
          </div>
        </div>

        {/* Copyright and Social Icons */}
        <div className="flex justify-between items-center">
          <p className="text-gray-400 text-sm">&copy; 2025 Cipher Pixel, Inc.</p>
          <div className="flex gap-5">
            <a href="#" className="text-blue-400 hover:text-blue-500 text-xl"><FaTwitter /></a>
            <a href="#" className="text-blue-600 hover:text-blue-700 text-xl"><FaFacebook /></a>
            <a href="#" className="text-blue-800 hover:text-blue-900 text-xl"><FaLinkedin /></a>
            <a href="#" className="text-red-600 hover:text-red-700 text-xl"><FaYoutube /></a>
          </div>
        </div>
      </div>
    </footer>
  );
}

export default Footer;
```

---

# 🏠 SECTION 7: Landing Page Components

## HeroSection.jsx

```javascript
// filepath: src/components/HeroSection.jsx
import { Link } from 'react-router-dom';

function HeroSection() {
  return (
    <section
      className="bg-cover bg-center bg-no-repeat py-20 min-h-[95vh] flex items-center justify-center flex-col w-full"
      style={{ backgroundImage: "url('/landingpage_image1.jpg')" }}
    >
      <div className="container mx-auto px-4 text-center">
        <h1 className="text-4xl md:text-5xl font-bold text-blue-700 mb-6">
          Unlock the Secret of Your Images
        </h1>
        <p className="text-lg text-gray-600 mb-8 max-w-2xl mx-auto">
          Discover the art of Image Steganography and encode hidden messsage effortlessly
        </p>
        <Link to="/embed">
          <button className="bg-blue-600 hover:bg-blue-700 text-white px-6 py-3 rounded-lg shadow-md transition">
            Start Encoding Now
          </button>
        </Link>
      </div>
    </section>
  );
}

export default HeroSection;
```

## AboutSection.jsx

```javascript
// filepath: src/components/AboutSection.jsx
function AboutSection() {
    return (
      <section className="py-16 bg-black">
        <div className="container mx-auto px-4 text-center bg-black flex flex-col justify-center items-center gap-10 p-10">
          <h1 className="text-6xl text-white mb-4 font-bold">About Us</h1>
          <p className="text-gray-400 max-w-2xl mx-auto text-[20px]">
            Image Steganography is the art of hiding secret information within images,
            ensuring secure communication and data protection.
            CipherPixel leverages advanced techniques to make invisible data storage 
            accessible and safe for everyone.
          </p>
          <img className="rounded-2xl h-100 w-[800px]" src="/Image 39.jpg" alt="About Image" />
        </div>
      </section>
    );
  }
  
export default AboutSection;
```

## FeaturesSection.jsx

```javascript
// filepath: src/components/FeaturesSection.jsx
function FeaturesSection() {
    const features = [
      { title: 'Encode Messages', desc: 'Hide any text message within an image using pixel manipulation.' },
      { title: 'Decode Easily', desc: 'Extract hidden messages from uploaded images in seconds.' },
      { title: 'No Installation Needed', desc: 'Works entirely in the browser with no need to install anything.' },
      { title: 'Secure and Private', desc: 'Everything runs locally — your data is not sent to any server.' },
    ];
  
    return (
      <section className="py-16 bg-gray-50">
        <div className="container mx-auto px-4">
          <h2 className="text-3xl font-semibold text-center text-gray-800 mb-10">Features</h2>
          <div className="grid md:grid-cols-2 gap-8">
            {features.map((feature, index) => (
              <div key={index} className="bg-white p-6 rounded-xl shadow-md hover:shadow-lg transition">
                <h3 className="text-xl font-bold text-blue-600 mb-2">{feature.title}</h3>
                <p className="text-gray-600">{feature.desc}</p>
              </div>
            ))}
          </div>
        </div>
      </section>
    );
  }
  
export default FeaturesSection;
```

## HowItWorks.jsx

```javascript
// filepath: src/components/HowItWorks.jsx
import React from 'react';

const steps = [
    { img: 'https://images.unsplash.com/photo-1517430816045-df4b7de11d1d', text: 'Select an Image from Your Device to Encode' },
    { img: 'https://static.vecteezy.com/...', text: 'Choose a Coding Method for Image Encoding' },
    { img: 'https://images.pexels.com/photos/1181675/pexels-photo-1181675.jpeg', text: 'Process the Image to Either Encode or Decode it' },
    { img: 'https://images.unsplash.com/photo-1504384308090-c894fdcc538d', text: 'Save the Encoded Image to Your Device' },
    { img: 'https://encrypted-tbn0.gstatic.com/...', text: 'View the Decoded Image for Verification' },
];

const HowItWorks = () => {
  return (
    <section className="bg-black text-white py-16 px-4">
      <div className="max-w-4xl mx-auto text-center">
        <h2 className="text-3xl font-bold mb-12">How It Works</h2>
        <div className="flex flex-col space-y-8 items-start">
          {steps.map((step, index) => (
            <div key={index} className="flex items-center space-x-6">
              <img src={step.img} alt={`Step ${index + 1}`} className="w-16 h-16 object-cover rounded-xl shadow-lg" />
              <p className="text-lg">{step.text}</p>
            </div>
          ))}
        </div>
      </div>
     <div className='flex items-center justify-center mt-35'>
     <div className='bg-violet-500 flex h-[500px] w-[80%] rounded-2xl'>
        <div className='flex flex-col gap-10 items-start justify-center p-10 w-[50%]'>
            <h1 className='text-6xl text-white mb-4 font-bold leading-18'>Ready to Secure Your Images?</h1>
            <p className="text-white max-w-2xl mx-auto text-[22px] leading-8">Protect your precious memory with CipherPixel!</p>
            <button className='bg-black text-white p-2 font-bold rounded-xl mt-10 cursor-pointer '>Join for Free</button>
        </div>
        <div className='h-[500px]'><img className='h-[500px]' src="/landingpage_image3.jpg" alt="image" /></div>
      </div>
     </div>
    </section>
  );
};

export default HowItWorks;
```

---

# 🤖 SECTION 8: AI Assistant - MessageAssistant.jsx

## File: `src/components/MessageAssistant.jsx`

```javascript
// filepath: src/components/MessageAssistant.jsx
import { useState } from 'react';

function MessageAssistant({ onSuggestion }) {
  const [loading, setLoading] = useState(false);
  const [suggestion, setSuggestion] = useState('');

  const handleSuggest = async () => {
    setLoading(true);
    try {
      const response = await fetch('https://api.openai.com/v1/chat/completions', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          Authorization: `Bearer ${import.meta.env.VITE_OPENAI_API_KEY}`,
        },
        body: JSON.stringify({
          model: 'gpt-3.5-turbo',
          messages: [
            {
              role: 'user',
              content: 'Suggest a short and fun secret message to hide in an image.',
            },
          ],
          max_tokens: 50,
        }),
      });

      const data = await response.json();
      const message = data.choices[0]?.message?.content?.trim();
      setSuggestion(message);
      onSuggestion(message);
    } catch (error) {
      console.error(error);
      setSuggestion('Failed to get suggestion.');
    }
    setLoading(false);
  };

  return (
    <div className="mt-4">
      <button
        onClick={handleSuggest}
        disabled={loading}
        className="bg-indigo-600 text-white px-4 py-2 rounded hover:bg-indigo-700 transition"
      >
        {loading ? 'Thinking...' : 'Suggest Message'}
      </button>

      {suggestion && (
        <p className="mt-2 text-gray-700 italic">💡 {suggestion}</p>
      )}
    </div>
  );
}

export default MessageAssistant;
```

### Function Explanation:

| Function | Purpose |
|----------|---------|
| `handleSuggest` | Call OpenAI API to get random message suggestion |
| `onSuggestion` | Callback to parent component with suggested message |
| `loading` state | Show "Thinking..." while API call in progress |

### API Call Flow:
```
User clicks button
    ↓
Set loading = true
    ↓
Fetch OpenAI API with API key from .env
    ↓
Get response from AI
    ↓
Set suggestion state
    ↓
Call onSuggestion callback
    ↓
Set loading = false
```

---

# 📄 SECTION 9: Page Components

## Home.jsx

```javascript
// filepath: src/pages/Home.jsx
import HeroSection from '../components/HeroSection';
import AboutSection from '../components/AboutSection';
import FeaturesSection from '../components/FeaturesSection';
import HowItWorks from '../components/HowItWorks';

function Home() {
  return (
    <>
      <HeroSection />
      <AboutSection />
      <HowItWorks/>
    </>
  );
}

export default Home;
```

## Embed.jsx

```javascript
// filepath: src/pages/Embed.jsx
import EmbedForm from '../components/EmbedForm';

function Embed() {
  return (
    <section className="py-16 bg-white">
      <div className="container mx-auto px-4">
        <h2 className="text-3xl font-semibold text-center text-blue-700 mb-8">
          Embed Message into Image
        </h2>
        <EmbedForm />
      </div>
    </section>
  );
}

export default Embed;
```

## Extract.jsx

```javascript
// filepath: src/pages/Extract.jsx
import ExtractForm from '../components/ExtractForm';

function Extract() {
  return (
    <section className="py-16 bg-white">
      <div className="container mx-auto px-4">
        <h2 className="text-3xl font-semibold text-center text-blue-700 mb-8">
          Extract Message from Image
        </h2>
        <ExtractForm />
      </div>
    </section>
  );
}

export default Extract;
```

## NotFound.jsx

```javascript
// filepath: src/pages/NotFound.jsx
import { Link } from 'react-router-dom';

function NotFound() {
  return (
    <section className="h-screen flex flex-col items-center justify-center text-center px-4">
      <h1 className="text-5xl font-bold text-blue-700 mb-4">404</h1>
      <p className="text-gray-600 mb-6">Oops! Page not found.</p>
      <Link to="/" className="text-blue-600 underline">Back to Home</Link>
    </section>
  );
}

export default NotFound;
```

---

# ⚙️ SECTION 10: Configuration Files

## package.json

```json
{
  "name": "frontend",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "lint": "eslint .",
    "preview": "vite preview"
  },
  "dependencies": {
    "@tailwindcss/vite": "^4.1.4",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "react-icons": "^5.5.0",
    "react-router-dom": "^7.5.3",
    "tailwindcss": "^4.1.4"
  },
  "devDependencies": {
    "@eslint/js": "^9.22.0",
    "@types/react": "^19.0.10",
    "@types/react-dom": "^19.0.4",
    "@vitejs/plugin-react": "^4.3.4",
    "eslint": "^9.22.0",
    "eslint-plugin-react-hooks": "^5.2.0",
    "eslint-plugin-react-refresh": "^0.4.19",
    "globals": "^16.0.0",
    "vite": "^6.3.1"
  }
}
```

### Dependencies Explained:

| Package | Version | Purpose |
|---------|---------|---------|
| `react` | ^19.0.0 | Core React library |
| `react-dom` | ^19.0.0 | React DOM rendering |
| `react-router-dom` | ^7.5.3 | Client-side routing |
| `react-icons` | ^5.5.0 | Icon library |
| `tailwindcss` | ^4.1.4 | CSS framework |
| `vite` | ^6.3.1 | Build tool |

---

# 🔄 SECTION 11: Data Flow Summary

## Complete Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         ENCODE (EMBED) FLOW                             │
└─────────────────────────────────────────────────────────────────────────┘

User Input          Processing              Output
─────────          ────────────            ──────
                                             
┌──────────┐      ┌──────────────┐       ┌──────────────┐
│  Image   │ ───► │ FileReader   │ ───►  │    Canvas    │
│  File    │      │ readAsDataURL│       │ drawImage()  │
└──────────┘      └──────────────┘       └──────┬───────┘
                                                │
                                                ▼
┌──────────┐      ┌──────────────┐       ┌──────────────┐
│  Secret  │ ───► │ getImageData │ ───►  │ LSB Algorithm│
│  Message │      │   ()         │       │ hideMessage  │
└──────────┘      └──────────────┘       └──────┬───────┘
                                                │
                                                ▼
                                         ┌──────────────┐
                                         │ putImageData │
                                         │     ()       │
                                         └──────┬───────┘
                                                │
                                                ▼
                                         ┌──────────────┐
                                         │ toDataURL()  │
                                         │    PNG       │
                                         └──────────────┘
                                                │
                                                ▼
                                         ┌──────────────┐
                                         │   Download   │
                                         │  Stego Image │
                                         └──────────────┘


┌─────────────────────────────────────────────────────────────────────────┐
│                         DECODE (EXTRACT) FLOW                           │
└─────────────────────────────────────────────────────────────────────────┘

User Input          Processing              Output
─────────          ────────────            ──────
                                             
┌──────────┐      ┌──────────────┐       ┌──────────────┐
│  Stego   │ ───► │ FileReader   │ ───►  │    Canvas    │
│  Image   │      │ readAsDataURL│       │ drawImage()  │
└──────────┘      └──────────────┘       └──────┬───────┘
                                                │
                                                ▼
                                         ┌──────────────┐
                                         │ getImageData │
                                         │     ()       │
                                         └──────┬───────┘
                                                │
                                                ▼
                                         ┌──────────────┐
                                         │   Extract    │
                                         │    LSB       │
                                         │   Algorithm  │
                                         └──────┬───────┘
                                                │
                                                ▼
                                         ┌──────────────┐
                                         │  Reconstruct │
                                         │   Message    │
                                         └──────┬───────┘
                                                │
                                                ▼
                                         ┌──────────────┐
                                         │   Display   │
                                         │   Message   │
                                         └──────────────┘
```

---

# 📊 SECTION 12: Capacity Calculation

## How Much Data Can Be Hidden?

```
Formula: Capacity = (Width × Height × 3) / 8 bytes

Where:
- Width = Image width in pixels
- Height = Image height in pixels  
- 3 = RGB channels (Red, Green, Blue)
- 8 = Bits per byte
```

### Examples:

| Image Size | Pixels | Max Message Size |
|------------|--------|------------------|
| 100×100    | 10,000 | ~3.75 KB |
| 500×500    | 250,000 | ~93.75 KB |
| 1000×1000  | 1,000,000 | ~375 KB |
| 1920×1080  | 2,073,600 | ~778 KB |

---

# ✅ END OF DOCUMENTATION
