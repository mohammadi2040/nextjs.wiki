import Header from "../components/Header";
import Sidebar from "../components/Sidebar";

export default function Dashboard() {
  return (
    <div className="flex h-screen bg-gray-100">
      {/* Sidebar */}
      <Sidebar />

      {/* بخش اصلی */}
      <div className="flex flex-col flex-1">
        {/* Header */}
        <Header />

        {/* Main Content */}
        <main className="flex-1 p-6">
          <div className="bg-white rounded-2xl shadow-md p-6 h-full">
            <h2 className="text-2xl font-bold mb-4">👩‍🎓 سلام! سوال درسی‌تو اینجا بپرس</h2>
            
            <textarea
              className="w-full border border-gray-300 rounded-xl p-3 mb-4 focus:outline-none focus:ring-2 focus:ring-blue-500"
              placeholder="مثلاً: معادله درجه دوم رو چطور حل کنم؟"
              rows={5}
            />

            <button className="bg-blue-600 hover:bg-blue-700 text-white px-6 py-3 rounded-xl">
              ارسال سوال
            </button>

            {/* جایی برای نمایش جواب‌ها */}
            <div className="mt-6 bg-gray-50 border rounded-xl p-4 h-40">
              <p className="text-gray-600">اینجا جواب هوش مصنوعی نمایش داده میشه...</p>
            </div>
          </div>
        </main>
      </div>
    </div>
  );
}