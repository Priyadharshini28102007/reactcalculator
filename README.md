# Ex04 Simple Calculator - React Project
## Date:02-12-2026
## Name : Priyadharshini E
## Reg No : 212225040318

## AIM
To  develop a Simple Calculator using React.js with clean and responsive design, ensuring a smooth user experience across different screen sizes.

## ALGORITHM
### STEP 1
Create a React App.

### STEP 2
Open a terminal and run:
  <ul><li>npx create-react-app simple-calculator</li>
  <li>cd simple-calculator</li>
  <li>npm start</li></ul>

### STEP 3
Inside the src/ folder, create a new file Calculator.js and define the basic structure.

### STEP 4
Plan the UI: Display screen, number buttons (0-9), operators (+, -, *, /), clear (C), and equal (=).

### STEP 5
Create a new file Calculator.css in src/ and add the styling.

### STEP 6
Open src/App.js and modify it.

### STEP 7
Start the development server.
  npm start

### STEP 8
Open http://localhost:3000/ in the browser.

### STEP 9
Test the calculator by entering numbers and operations.

### STEP 10
Fix styling issues and refine content placement.

### STEP 11
Deploy the website.

### STEP 12
Upload to GitHub Pages for free hosting.

## PROGRAM
```
Calculator.js


import React, { useState } from "react";
import "./Calculator.css";

function Calculator() {
  const [display, setDisplay] = useState("");

  const handleClick = (value) => {
    if (value === "C") {
      setDisplay("");
    } 
    else if (value === "=") {
      try {
        if (!/^[0-9+\-*/.() ]+$/.test(display)) {
          setDisplay("Error");
          return;
        }
        const result = Function('"use strict"; return (' + display + ')')();
        setDisplay(String(result));
      } catch {
        setDisplay("Error");
      }
    } 
    else {
      setDisplay(display === "Error" ? value : display + value);
    }
  };

  const buttons = [
    "7", "8", "9", "/",
    "4", "5", "6", "*",
    "1", "2", "3", "-",
    "C", "0", "=", "+"
  ];

  return (
    <div className="calculator">
      <h2>Simple Calculator</h2>
      <input type="text" value={display} readOnly />
      <div className="buttons">
        {buttons.map((btn) => (
          <button
            key={btn}
            onClick={() => handleClick(btn)}
            className={btn === "=" ? "equal" : ""}
          >
            {btn}
          </button>
        ))}
      </div>
    </div>
  );
}

export default Calculator;

calculator.css


body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #e8eaf6;
}

.calculator {
  width: 300px;
  margin: 70px auto;
  padding: 20px;
  background: white;
  border-radius: 15px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.2);
  text-align: center;
}

.calculator h2 {
  color: #303f9f;
}

.calculator input {
  width: 90%;
  height: 45px;
  margin-bottom: 15px;
  padding: 5px;
  font-size: 22px;
  text-align: right;
  border: 2px solid #9fa8da;
  border-radius: 8px;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

.buttons button {
  height: 55px;
  font-size: 20px;
  border: none;
  border-radius: 8px;
  background: #c5cae9;
  cursor: pointer;
}

.buttons button:hover {
  background: #9fa8da;
}

.buttons .equal {
  background: #3949ab;
  color: white;
}

.buttons .equal:hover {
  background: #283593;
}

@media (max-width: 400px) {
  .calculator {
    width: 80%;
  }
}

app.js


import React from "react";
import Calculator from "./Calculator";

function App() {
  return (
    <div>
      <Calculator />
    </div>
  );
}

export default App;

```


## OUTPUT
![alt text](<Screenshot 2026-12-02 105322.png>)

## RESULT
The program for developing a simple calculator in React.js is executed successfully.
