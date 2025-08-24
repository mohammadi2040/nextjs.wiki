// pages/api/auth.js

import * as authService from "../../services/authService";

export default async function handler(req, res) {
  const { method } = req;

  try {
    if (method === "POST") {
      const { action, ...data } = req.body;

      if (action === "login") {
        const user = await authService.login(data);
        return res.status(200).json({ user });
      }

      if (action === "register") {
        const user = await authService.register(data);
        return res.status(201).json({ user });
      }

      if (action === "refresh") {
        const token = await authService.refreshToken();
        if (!token) return res.status(401).json({ message: "Unauthorized" });
        return res.status(200).json({ token });
      }

      return res.status(400).json({ message: "Invalid action" });
    } else {
      res.setHeader("Allow", ["POST"]);
      return res.status(405).end(`Method ${method} Not Allowed`);
    }
  } catch (error) {
    console.error("Auth API Error:", error);
    return res.status(500).json({ message: error.message || "Internal Server Error" });
  }
}