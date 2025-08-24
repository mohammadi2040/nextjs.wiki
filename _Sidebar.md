// components/Sidebar.js

import Link from "next/link";
import { useAuth } from "../contexts/AuthContext";

export default function Sidebar() {
  const { user, logout } = useAuth();

  return (
    <aside className="w-64 min-h-screen bg-white shadow-lg p-6 flex flex-col">
      <h2 className="text-2xl font-bold text-blue-600 mb-8">AI Tutor</h2>

      <nav className="flex flex-col space-y-4">
        <Link href="/dashboard"><a className="text-gray-700 hover:text-blue-500">داشبورد</a></Link>
        <Link href="/questions"><a className="text-gray-700 hover:text-blue-500">سوالات</a></Link>
        <Link href="/profile"><a className="text-gray-700 hover:text-blue-500">پروفایل</a></Link>
        {!user && <Link href="/login"><a className="text-gray-700 hover:text-blue-500">ورود</a></Link>}
        {user && <button onClick={logout} className="text-red-500 hover:text-red-600 text-left">خروج</button>}
      </nav>

      <div className="mt-auto text-gray-400 text-sm">
        © 2025 AI Tutor
      </div>
    </aside>
  );
}