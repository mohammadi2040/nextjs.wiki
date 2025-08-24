// pages/api/ai.js

import { getAIAnswer } from "../../services/aiService";

export default async function handler(req, res) {
  if (req.method !== "POST") {
    return res.status(405).json({ message: "Method not allowed" });
  }

  const { question } = req.body;

  if (!question) {
    return res.status(400).json({ message: "Question is required" });
  }

  try {
    const answer = await getAIAnswer(question);
    return res.status(200).json({ answer });
  } catch (error) {
    console.error("AI Error:", error);
    return res.status(500).json({ message: "Internal Server Error" });
  }
}