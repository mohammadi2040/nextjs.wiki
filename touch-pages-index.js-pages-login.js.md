export default function Home() {
  return (
    <div className="min-h-screen flex flex-col items-center justify-center bg-gray-50">
      <div className="text-center max-w-xl p-6">
        <h1 className="text-4xl font-bold mb-4">
          یادگیری هوشمند، تمرین بدون توقف
        </h1>
        <p className="text-lg text-gray-700 mb-6">
          با پلتفرم هوش مصنوعی ما، دروس خود را تمرین کنید، مشکلات خود را حل کنید و پیشرفت تحصیلی خود را به سطح بعدی ببرید.
        </p>
        <button className="bg-blue-600 text-white px-6 py-3 rounded-lg hover:bg-blue-700">
          شروع کنید
        </button>
      </div>
    </div>
  );
}