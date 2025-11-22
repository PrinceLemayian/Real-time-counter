# Real-Time Character Counter

A small JavaScript project to practice DOM manipulation, event handling, and dynamic updates. This project provides a live character counter for a textarea with a maximum limit, highlighting when the limit is reached.

---

## Features

- Real-time character count for a textarea
- Maximum character limit enforced (50 characters)
- Counter text turns red when the limit is reached
- Automatic trimming of extra input beyond the limit
- Responsive, styled card layout

---

## How It Works

1. **HTML Structure:**

   - A `<textarea>` element for user input
   - A `<p>` element to display character count
   - Wrapped inside a styled `.card` container

2. **CSS Styling:**

   - Card centered on screen with gradient background
   - Rounded corners, shadow, and spacing
   - Responsive and visually appealing layout

3. **JavaScript Logic:**

   - `updateCount()` function tracks the length of input
   - If the input exceeds 50 characters, it is automatically trimmed
   - Updates the counter text dynamically
   - Changes counter color to red when the maximum is reached, black otherwise

---

## Code Example

### JavaScript

```js
const textInput = document.getElementById("text-input");
const charCount = document.getElementById("char-count");
textInput.setAttribute("maxlength", "50");

function updateCount() {
  let text = textInput.value;

  if (text.length > 50) {
    text = text.slice(0, 50);
    textInput.value = text;
  }

  charCount.textContent = `Character Count: ${text.length}/50`;

  if (text.length === 50) {
    charCount.style.color = "red";
  } else {
    charCount.style.color = "black";
  }
}

textInput.addEventListener("input", updateCount);
```

### HTML

```html
<div class="card">
  <h1>Real Time Character Counter</h1>
  <textarea
    placeholder="Type something..."
    id="text-input"
    rows="7"
    cols="50"
  ></textarea>
  <p id="char-count">Character Count: 0/50</p>
</div>
```

### CSS

```css
body {
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #e0eafc, #cfdef3);
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
}

.card {
  background-color: #fff;
  border-radius: 1.5rem;
  box-shadow: 0 7px 10px rgba(0, 0, 0, 0.01);
  width: 400px;
  text-align: center;
  display: flex;
  flex-direction: column;
  gap: 3rem;
  padding: 2rem;
}

#text-input {
  height: 150px;
  border-radius: 1rem;
  border: 1px solid #919191;
  font-size: 1rem;
  resize: vertical;
  outline: none;
  padding: 1rem;
}
```

---

## Usage

1. Clone the repository:

   ```bash
   git clone https://github.com/PrinceLemayian/Real-time-counter.git
   ```

2. Open `index.html` in your browser.
3. Type in the textarea and watch the live character count update.
4. Once the count reaches 50, the counter text turns red and additional characters are trimmed.

---

## Technologies Used

- HTML
- CSS
- JavaScript (Vanilla)

---

## Author

Prince Lemayian – [GitHub Profile](https://github.com/PrinceLemayian)
