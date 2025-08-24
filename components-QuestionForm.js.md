import { useState } from "react";

export default function QuestionForm() {
  const [question, setQuestion] = useState("");
  const [answer, setAnswer] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault();
    // اینجا بعداً می‌تونی درخواست API به AI بزنی
    setAnswer(`جواب سوال شما: "${question}" (اینجا جواب AI قرار می‌گیرد)`);
    setQuestion("");
  };

  return (
    <div className="bg-white p-6 rounded-lg shadow-md max-w-xl mx-auto">
      <h2 className="text-2xl font-semibold mb-4">رفع اشکال با AI</h2>
      
      <form onSubmit={handleSubmit} className="flex flex-col space-y-4">
        <textarea
          className="border p-3 rounded-lg w-full h-32"
          placeholder="سوال خود را اینجا وارد کنید..."
          value={question}
          onChange={(e) => setQuestion(e.target.value)}
          required
        />
        <button
          type="submit"
          className="bg-blue-600 text-white px-6 py-3 rounded-lg hover:bg-blue-700"
        >
          ارسال سوال
        </button>
      </form>

      {answer && (
        <div className="mt-6 p-4 bg-gray-100 rounded-lg">
          <h3 className="font-semibold mb-2">پاسخ AI:</h3>
          <p>{answer}</p>
        </div>
      )}
    </div>
  );
}