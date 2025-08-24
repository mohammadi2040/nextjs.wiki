import Link from "next/link";

export default function Header({ user }) {
  return (
    <header className="bg-blue-600 text-white p-4 flex justify-between items-center">
      {/* لوگو */}
      <Link href="/">
        <h1 className="text-xl font-bold cursor-pointer">AI Tutor</h1>
      </Link>

      {/* منوی ناوبری */}
      <nav className="flex space-x-4">
        <Link href="/">خانه</Link>
        {user ? (
          <>
            <Link href="/dashboard">داشبورد</Link>
            <button className="bg-red-500 px-3 py-1 rounded" onClick={() => alert("خروج انجام شد")}>
              خروج
            </button>
          </>
        ) : (
          <Link href="/login" className="bg-green-500 px-3 py-1 rounded">
            ورود / ثبت‌نام
          </Link>
        )}
      </nav>
    </header>
  );
}