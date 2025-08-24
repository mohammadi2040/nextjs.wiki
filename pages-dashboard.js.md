export default function Dashboard() {
  const userName = "علیرضا"; // بعداً از دیتابیس یا context بگیر

  return (
    <div className="min-h-screen bg-gray-50 p-6">
      <h1 className="text-3xl font-bold mb-6">سلام {userName}! آماده‌ای تا امروز درس‌هایت را مرور کنی؟</h1>
      
      {/* Quick Practice */}
      <div className="mb-6">
        <h2 className="text-2xl font-semibold mb-2">تمرین سریع</h2>
        <button className="bg-blue-600 text-white px-6 py-3 rounded-lg hover:bg-blue-700">
          شروع تمرین امروز
        </button>
      </div>

      {/* Problem Solver */}
      <div className="mb-6">
        <h2 className="text-2xl font-semibold mb-2">رفع اشکال با AI</h2>
        <textarea
          className="w-full p-3 border rounded-lg mb-2"
          placeholder="سوالت رو اینجا بنویس..."
        />
        <button className="bg-green-600 text-white px-6 py-3 rounded-lg hover:bg-green-700">
          حل کن
        </button>
      </div>

      {/* Progress Overview */}
      <div>
        <h2 className="text-2xl font-semibold mb-2">پیشرفت تو</h2>
        <div className="bg-white p-4 rounded-lg shadow">
          <p>درصد تسلط روی درس‌ها: 75%</p>
          <p>تمرین‌های حل شده: 32</p>
        </div>
      </div>
    </div>
  );
}