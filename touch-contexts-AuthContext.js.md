import { createContext, useContext, useState, useEffect } from "react";

// ساخت Context
const AuthContext = createContext();

// Provider که کل برنامه رو پوشش می‌ده
export function AuthProvider({ children }) {
  const [user, setUser] = useState(null); // اطلاعات کاربر
  const [loading, setLoading] = useState(true); // وضعیت بارگذاری

  // شبیه‌سازی ورود کاربر از localStorage یا API
  useEffect(() => {
    const savedUser = JSON.parse(localStorage.getItem("user"));
    if (savedUser) {
      setUser(savedUser);
    }
    setLoading(false);
  }, []);

  // تابع ورود
  const login = (userData) => {
    setUser(userData);
    localStorage.setItem("user", JSON.stringify(userData));
  };

  // تابع خروج
  const logout = () => {
    setUser(null);
    localStorage.removeItem("user");
  };

  return (
    <AuthContext.Provider value={{ user, login, logout, loading }}>
      {children}
    </AuthContext.Provider>
  );
}

// هوک کمکی برای دسترسی راحت
export const useAuth = () => useContext(AuthContext);# ## ### 