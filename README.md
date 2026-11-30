## **Code-Along: CSS Animations**

### **What We're Building**

A page of boxes that move, spin, bounce, and pulse — all with CSS, no JavaScript. Three tools, in order:

1. **Transitions** — smooth changes between two states (like on hover)
2. **Transforms** — moving, rotating, and scaling things
3. **Keyframes** — animations that run on their own, with as many steps as you want

---

### **Getting Set Up**

**1. Click the green "Use this template" button** at the top of this page, then choose **Create a new repository**.

**2. Name your repository** using this convention:

`f26-nyu-codealong-css-animations-lastname-firstname`

**3. Click "Create repository."** Check that the name at the top is yours before continuing.

**4. Click the green "Code" button, open the "Codespaces" tab, and click "Create codespace on main."**

**5. Open your page.** Right-click `index.html` in the file explorer and choose **Open with Live Server**.

**6. Open `style.css`.** It has comments marking where each step goes. We'll type it together, one step at a time.

> **Coming back later?** Go to your repo, click **Code**, open the **Codespaces** tab, and choose your existing codespace. You don't need to create a new one.

---

### **The Files**

| File | What it is |
| --- | --- |
| `index.html` | The page with all the boxes. **You won't edit this** (except for one line, below). |
| `style.css` | **Your file.** Comments mark where each step goes. |
| `completed-style.css` | The finished answer. Check against it *after* class, not before. |

**Want to see the finished result first?** In `index.html`, change `href="style.css"` to `href="completed-style.css"`, save, and look at the page. **Change it back before you start coding**, or you won't see your own work.

Every box has two classes: `box` (the blue square, already styled) and a step class like `step1`. You'll write CSS for the step classes.

---

## **Part 1: Transitions**

> **The big idea:** A transition needs a **trigger** — something that changes the element from state A to state B. We'll use `:hover`. The transition makes the change smooth instead of instant.

### **Step 1: Your first transition**

Start by changing the color on hover:

```css
.step1:hover {
  background-color: tomato;
}
```

Hover over box 1. The color *snaps* instantly. Now add the transition to the box itself (not the hover):

```css
.step1 {
  transition: background-color 0.3s;
}
```

Hover again. Now it fades. `transition` says: *"when this property changes, take 0.3 seconds to do it."*

> **Why on `.step1` and not `.step1:hover`?** On the normal state, the animation runs both ways — when you hover *and* when you leave.

### **Step 2: Animate more than one thing**

```css
.step2 {
  transition: all 0.3s;
}

.step2:hover {
  transform: scale(1.2);
  border-radius: 50%;
}
```

`all` means "animate every property that changes." The box grows and becomes a circle at the same time.

### **Step 3: Timing and delay**

A timing function controls the *feel* of the motion. An optional second time is a **delay** before it starts.

```css
.step3a { transition: transform 1s ease; }
.step3b { transition: transform 1s linear; }
.step3c { transition: transform 1s ease-in-out 0.5s; }

.step3a:hover,
.step3b:hover,
.step3c:hover {
  transform: translateY(80px);
}
```

Hover over each box and compare:

- `ease` — starts fast, slows at the end (the default)
- `linear` — same speed the whole time (feels robotic)
- `ease-in-out` — slow start, slow end (feels natural). This one also waits `0.5s` before moving.

---

## **Part 2: Transforms**

> **The big idea:** `transform` moves, rotates, or resizes an element **without pushing other elements around**. Animating `transform` and `opacity` is the smoothest kind of animation for the browser — use them whenever you can.

### **Step 4: translate, rotate, scale — then combine them**

```css
.step4a,
.step4b,
.step4c,
.step4d {
  transition: transform 0.3s, box-shadow 0.3s;
}

.step4a:hover { transform: translateX(20px); }
.step4b:hover { transform: rotate(45deg); }
.step4c:hover { transform: scale(1.3); }

.step4d:hover {
  transform: translateY(-10px) rotate(5deg);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.3);
}
```

- `translateX(20px)` — slides right 20px (`translateY` moves up/down)
- `rotate(45deg)` — turns 45 degrees
- `scale(1.3)` — grows to 130% size
- The **lift** box combines two transforms plus a shadow — like picking up a card. You'll see this all over real websites.

> **Careful:** Only **one** `transform` line works per rule. If you write two, the second replaces the first. Put them on one line, separated by spaces.

---

## **Part 3: Keyframes**

> **The big idea:** Keyframes don't need a trigger. They run as soon as the page loads. Describe the steps with `@keyframes`, give it a name, then attach that name to an element.

### **Step 5: Your first @keyframes — fade in**

```css
@keyframes fadeIn {
  from { opacity: 0; }
  to   { opacity: 1; }
}

.step5 {
  animation-name: fadeIn;
  animation-duration: 2s;
}
```

Refresh the page. The box fades in over 2 seconds. Two parts, always:

1. **`@keyframes fadeIn`** — defines the animation (you make up the name)
2. **`animation-name: fadeIn`** — puts it on an element

### **Step 6: Percent steps — bounce**

`from` and `to` only give you two steps (`0%` and `100%`). Percentages let you add as many as you want:

```css
@keyframes bounce {
  0%   { transform: translateY(0); }
  50%  { transform: translateY(-40px); }
  100% { transform: translateY(0); }
}

.step6 {
  animation-name: bounce;
  animation-duration: 1s;
  animation-iteration-count: infinite;
}
```

The box goes up halfway through, then comes back down. `infinite` makes it repeat forever.

### **Step 7: The shorthand + alternate — pulse**

Writing several `animation-` lines gets long. Put them all on one line:

```css
@keyframes pulse {
  from { transform: scale(1); }
  to   { transform: scale(1.2); }
}

.step7 {
  animation: pulse 0.8s ease-in-out infinite alternate;
}
```

`alternate` plays forward, then backward, then forward... so it grows and shrinks smoothly instead of jumping back to the start.

The order to remember: **name → duration → timing → how many times → direction**.
