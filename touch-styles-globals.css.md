/* styles/globals.css */

/* ===== Reset CSS ===== */
*,
*::before,
*::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  font-size: 16px;
  scroll-behavior: smooth;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #f5f6fa;
  color: #2f3640;
  line-height: 1.6;
}

/* ===== Typography ===== */
h1, h2, h3, h4, h5, h6 {
  font-weight: 600;
  color: #2f3640;
  margin-bottom: 1rem;
}

p {
  margin-bottom: 1rem;
}

/* ===== Links ===== */
a {
  text-decoration: none;
  color: #0984e3;
  transition: color 0.2s;
}

a:hover {
  color: #74b9ff;
}

/* ===== Buttons ===== */
button {
  cursor: pointer;
  background-color: #0984e3;
  color: white;
  border: none;
  padding: 0.6rem 1.2rem;
  border-radius: 0.5rem;
  font-size: 1rem;
  transition: background-color 0.2s;
}

button:hover {
  background-color: #74b9ff;
}

/* ===== Inputs ===== */
input, textarea {
  width: 100%;
  padding: 0.6rem 1rem;
  border: 1px solid #dcdde1;
  border-radius: 0.5rem;
  font-size: 1rem;
  outline: none;
  transition: border-color 0.2s;
}

input:focus, textarea:focus {
  border-color: #0984e3;
}

/* ===== Containers & Cards ===== */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
}

.card {
  background-color: white;
  border-radius: 1rem;
  padding: 2rem;
  box-shadow: 0 4px 12px rgba(0,0,0,0.08);
  margin-bottom: 2rem;
}

/* ===== Utility Classes ===== */
.text-center {
  text-align: center;
}

.mt-1 { margin-top: 0.25rem; }
.mt-2 { margin-top: 0.5rem; }
.mt-3 { margin-top: 1rem; }
.mb-1 { margin-bottom: 0.25rem; }
.mb-2 { margin-bottom: 0.5rem; }
.mb-3 { margin-bottom: 1rem; }

.hidden { display: none; }