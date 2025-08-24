// services/authService.js

const API_URL = "https://your-api.com"; // جایگزین با آدرس سرور واقعی

// ذخیره توکن و کاربر
function saveAuthData(token, user) {
  localStorage.setItem("token", token);
  localStorage.setItem("user", JSON.stringify(user));
}

// حذف توکن و کاربر
function clearAuthData() {
  localStorage.removeItem("token");
  localStorage.removeItem("user");
}

// ثبت‌نام
export async function register({ name, email, password }) {
  const res = await fetch(`${API_URL}/register`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ name, email, password }),
  });

  if (!res.ok) {
    const error = await res.json();
    throw new Error(error.message || "خطا در ثبت‌نام");
  }

  const data = await res.json();
  saveAuthData(data.token, data.user);
  return data.user;
}

// ورود
export async function login({ email, password }) {
  const res = await fetch(`${API_URL}/login`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ email, password }),
  });

  if (!res.ok) {
    const error = await res.json();
    throw new Error(error.message || "خطا در ورود");
  }

  const data = await res.json();
  saveAuthData(data.token, data.user);
  return data.user;
}

// خروج
export function logout() {
  clearAuthData();
}

// گرفتن کاربر فعلی
export function getCurrentUser() {
  const user = localStorage.getItem("user");
  return user ? JSON.parse(user) : null;
}

// گرفتن توکن
export function getToken() {
  return localStorage.getItem("token");
}

// رفرش توکن خودکار
export async function refreshToken() {
  const token = getToken();
  if (!token) return null;

  const res = await fetch(`${API_URL}/refresh-token`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${token}`,
    },
  });

  if (!res.ok) {
    logout();
    return null;
  }

  const data = await res.json();
  saveAuthData(data.token, data.user);
  return data.token;
}