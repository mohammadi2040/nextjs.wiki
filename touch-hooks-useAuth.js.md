import { useContext } from "react";
import { AuthContext } from "../contexts/AuthContext";

export default function useAuth() {
  const context = useContext(AuthContext);

  if (!context) {
    throw new Error("useAuth must be used within an AuthProvider");
  }

  return context;
}
import useAuth from "../hooks/useAuth";

export default function Dashboard() {
  const { user, login, logout } = useAuth();

  return (
    <div>
      <h1>سلام {user?.name || "مهمان"}</h1>
      {user ? (
        <button onClick={logout}>خروج</button>
      ) : (
        <button onClick={() => login({ name: "علیرضا" })}>ورود تست</button>
      )}
    </div>
  );
}