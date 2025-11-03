# index.js
Chatbot
import express from "express";
import axios from "axios";

const app = express();
app.use(express.json());

// Rota para verificar o webhook
app.get("/webhook", (req, res) => {
  const VERIFY_TOKEN = "meu_token_secreto";

  const mode = req.query["hub.mode"];
  const token = req.query["hub.verify_token"];
  const challenge = req.query["hub.challenge"];

  if (mode && token === VERIFY_TOKEN) {
    res.status(200).send(challenge);
  } else {
    res.sendStatus(403);
  }
});

// Rota para receber mensagens e responder automaticamente
app.post("/webhook", async (req, res) => {
  const message = req.body.entry?.[0]?.changes?.[0]?.value?.messages?.[0];

  if (message && message.text) {
    const from = message.from; // número do remetente
    const msgBody = message.text.body.toLowerCase();

    let reply = "Desculpe, não entendi sua mensagem.";

    if (msgBody.includes("oi") || msgBody.includes("olá")) {
      reply = "Olá! 👋 Seja bem-vindo ao nosso atendimento automático.";
    } else if (msgBody.includes("horário")) {
      reply = "Nosso horário de atendimento é de segunda a sexta, das 8h às 18h.";
    } else if (msgBody.includes("endereço")) {
      reply = "Estamos localizados na Rua das Flores, nº 123, Centro.";
    } else if (msgBody.includes("ajuda")) {
      reply = "Claro! Você pode pedir informações sobre: horário, endereço, contato.";
    }

    await axios.post(`https://graph.facebook.com/v20.0/SEU_PHONE_ID/messages`, {
      messaging_product: "whatsapp",
      to: from,
      text: { body: reply }
    }, {
      headers: {
        Authorization: `Bearer SEU_TOKEN_META`,
        "Content-Type": "application/json"
      }
    });
  }

  res.sendStatus(200);
});

app.listen(3000, () => console.log("✅ Chatbot rodando na porta 3000"));

