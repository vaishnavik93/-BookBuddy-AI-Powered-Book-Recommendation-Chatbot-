# 📚 BookBuddy – AI-Powered Book Recommendation Chatbot Frontend

BookBuddy is a smart, beautiful, and fully responsive frontend designed to showcase AI-based book recommendations categorized by genre, mood, trends, and surprise picks. It is built to work seamlessly with IBM Watson Assistant as the backend chatbot.

## 🌟 Features

- 🔥 Trending book recommendations
- 💖 Genre-based categories (Romance, Thriller, Fantasy, etc.)
- 🎭 Mood-based picks (Fun, Dreamy, Dark, Emotional)
- 🎲 Random "Surprise Me" recommendations
- 📸 Real book cover images with direct links to buy
- 💬 Integrates with IBM Watson Assistant (just paste your script)

## 🖼️ Preview

![BookBuddy Preview](https://m.media-amazon.com/images/I/91XQi9xMefL._SY466_.jpg)

> View in browser by opening `book1.html`

---

## 💻 How to Use

1. **Clone or Download** this repository.
2. Open `book1.html` in any web browser.
3. To add your chatbot:
   - Replace the following code with your IBM Watson Assistant script:
     ```html
     <script>
       window.watsonAssistantChatOptions = {
         integrationID: "YOUR_INTEGRATION_ID", 
         region: "YOUR_REGION",
         serviceInstanceID: "YOUR_INSTANCE_ID",
         onLoad: function(instance) { instance.render(); }
       };
       setTimeout(function() {
         const t = document.createElement('script');
         t.src = "https://web-chat.global.assistant.watson.appdomain.cloud/loadWatsonAssistantChat.js";
         document.head.appendChild(t);
       });
     </script>
     ```

---

## 📂 Project Structure

📁 BookBuddy/
┣ 📄 book1.html ← Main frontend HTML file
┣ 📄 README.md ← You're here!
