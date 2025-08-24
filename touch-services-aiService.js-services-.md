export async function getAIAnswer(question) {
  // اینجا می‌تونی API واقعی OpenAI یا سرویس خودت رو صدا بزنی
  // فعلاً شبیه‌سازی پاسخ:
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve(`جواب شبیه‌سازی شده برای سوال: "${question}"`);
    }, 1000);
  });
}