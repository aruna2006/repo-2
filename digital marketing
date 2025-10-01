import gradio as gr
from transformers import pipeline
import threading
import time
import random
from functools import partial

# --- Global State & Models ---

# Load AI models
# These models are downloaded on the first run and cached.
image2text = pipeline("image-to-text", model="nlpconnect/vit-gpt2-image-captioning")
story_generator = pipeline("text-generation", model="gpt2")

# Global state to manage order information
order_state = {"status": "idle", "order_id": None, "history": [], "price": None}

# Global state for customer profile
profile_data = {"name": "Demo User", "email": "user@example.com", "phone": "+91-9876543210"}

# --- Core Functions ---

def regenerate_story(image, user_story, price):
    """Generates a new story and pitch based on an image and user input."""
    if not image:
        return None, "⚠ Please upload an image first.", gr.update(visible=False), gr.update(visible=False)

    caption_result = image2text(image)
    caption = caption_result[0]["generated_text"]

    if not user_story.strip():
        user_story = "No story provided."

    prompt_story = f"User wrote: {user_story}\n\nRewrite this into a meaningful, polished short story about {caption}."
    story_result = story_generator(prompt_story, max_length=150, num_return_sequences=1)
    story = story_result[0]["generated_text"]

    prompt_pitch = f"{caption}. Write a persuasive product advertisement to sell this item for ₹{price}."
    pitch_result = story_generator(prompt_pitch, max_length=100, num_return_sequences=1)
    pitch = pitch_result[0]["generated_text"]

    product_card = f"""
    <div style="border:1px solid #ddd; border-radius:12px; padding:20px;
                box-shadow:0 4px 8px rgba(0,0,0,0.1); background:#fff;">
        <h2 style="color:#222;">🛍 {caption}</h2>
        <p style="font-size:18px; color:#2e7d32; font-weight:bold;">💰 Price: ₹{price}</p>

        <h3>📖 Your Story (before):</h3>
        <p style="color:#777;">{user_story}</p>

        <h3>✨ AI Meaningful Story:</h3>
        <p style="color:#555;">{story}</p>

        <h3>📢 Sales Pitch:</h3>
        <p style="color:#444;">{pitch}</p>
    </div>
    """
    return image, product_card, gr.update(visible=True), gr.update(visible=True)

def buy_order(method, price):
    """Simulates placing an order and sets a timer for auto-confirmation."""
    order_state["status"] = "pending"
    order_state["order_id"] = f"ORD{random.randint(10000, 99999)}"
    order_state["price"] = price
    def auto_confirm():
        time.sleep(60)  # Waits for 60 seconds
        if order_state["status"] == "pending":
            order_state["status"] = "confirmed"
            order_state["history"].append(f"Order {order_state['order_id']} ✅ Confirmed at ₹{price}")

    threading.Thread(target=auto_confirm, daemon=True).start()

    msg = (
        f"✅ Order placed via *{method}*.\n"
        f"🆔 Order ID: {order_state['order_id']}\n"
        f"💰 Price: ₹{price}\n"
        "⏳ You have 1 minute to cancel."
    )

    return msg, gr.update(visible=True), gr.update(visible=False), update_profile_display()

def cancel_order():
    """Cancels a pending order."""
    order_state["status"] = "cancelled"
    if order_state.get("order_id"):
        order_state["history"].append(f"Order {order_state['order_id']} ❌ Cancelled")
    return "❌ Your order has been cancelled.", gr.update(visible=False), gr.update(visible=False), update_profile_display()

def check_status():
    """Checks the status of the current order and updates the UI if confirmed."""
    if order_state["status"] == "confirmed":
        track_url = f"https://example.com/track/{order_state['order_id']}"
        msg = (
            f"🎉 Your order is confirmed!\n\n"
            f"🆔 Order ID: {order_state['order_id']}\n"
            f"📦 [Track Order Here]({track_url})"
        )
        return msg, gr.update(visible=False), gr.update(visible=True), update_profile_display()

    return gr.update(), gr.update(), gr.update(), gr.update()

def collect_feedback(feedback_text, rating):
    """Handles feedback submission."""
    return f"✅ Thanks for your feedback!\n\n⭐ Rating: {rating}\n📝 Review: {feedback_text}"

def update_profile_display():
    """Generates the HTML for the profile display."""
    history = "<br>".join(order_state["history"]) if order_state["history"] else "No past orders yet."
    html = f"""
    <div style="padding:10px; background:#fff; border-radius:10px;">
        <h3>👤 My Profile</h3>
        <p><b>Name:</b> {profile_data['name']}</p>
        <p><b>Email:</b> {profile_data['email']}</p>
        <p><b>Phone:</b> {profile_data['phone']}</p>
        <h4>📦 Order History</h4>
        <p>{history}</p>
    </div>
    """
    return html

def toggle_profile_edit():
    """Makes profile fields editable and shows the Save button."""
    return gr.update(interactive=True), gr.update(interactive=True), gr.update(interactive=True), gr.update(visible=True), gr.update(visible=False)

def save_profile(name, email, phone):
    """Saves the new profile data and makes fields non-interactive."""
    profile_data['name'] = name
    profile_data['email'] = email
    profile_data['phone'] = phone
return (
        update_profile_display(),
        gr.update(interactive=False),
        gr.update(interactive=False),
        gr.update(interactive=False),
        gr.update(visible=False),
        gr.update(visible=True)
    )

# Helper functions to call buy_order with method and price
def buy_with_upi(price):
    return buy_order("UPI Apps", price)

def buy_with_razorpay(price):
    return buy_order("Razorpay", price)

# --- Gradio UI Layout ---
with gr.Blocks(title="AI Shopping App", css="""
    body {background:#f5f5f5;}
    .gr-button {font-size:15px; padding:10px 16px; border-radius:10px;}
    #upi {background:#e91e63; color:white;}
    #razor {background:#1976d2; color:white;}
    #cancel {background:#d32f2f; color:white;}
    #track {background:#388e3c; color:white;}
""") as demo:

    with gr.Tab("🏠 Home"):
        gr.Markdown("## Welcome to the AI Shopping App 🛍\nUpload your image, write a story, set your price, and let AI refine it beautifully!")

    with gr.Tab("👤 Profile"):
        gr.Markdown("Click the button below to edit your profile information.")

        profile_display = gr.HTML(value=update_profile_display())

        # Editable profile fields - initially not interactive
        name_input = gr.Textbox(label="Name", value=profile_data['name'], interactive=False)
        email_input = gr.Textbox(label="Email", value=profile_data['email'], interactive=False)
        phone_input = gr.Textbox(label="Phone", value=profile_data['phone'], interactive=False)

        with gr.Row():
            save_btn = gr.Button("💾 Save Profile", visible=False)
            edit_btn = gr.Button("✏ Edit Profile", visible=True)

        # Event listeners for the profile tab
        edit_btn.click(toggle_profile_edit, [], [name_input, email_input, phone_input, save_btn, edit_btn])
        save_btn.click(save_profile, [name_input, email_input, phone_input],
                       [profile_display, name_input, email_input, phone_input, save_btn, edit_btn])

    with gr.Tab("🛍 Product Page"):
         with gr.Row():
            with gr.Column(scale=1):
                img_input = gr.Image(type="filepath", label="Upload Product Image")
                user_story_in = gr.Textbox(label="Tell your story about this image")
                price_in = gr.Number(label="Set Product Price (₹)", value=499, precision=0)
                gen_btn = gr.Button("✨ Regenerate My Story with AI")
            with gr.Column(scale=2):
                img_out = gr.Image(interactive=False)
                product_info_out = gr.HTML()
                upi_btn = gr.Button("👉 Buy with UPI", elem_id="upi", visible=False)
                razorpay_btn = gr.Button("💳 Buy with Razorpay", elem_id="razor", visible=False)
                order_status = gr.Markdown()
                cancel_btn = gr.Button("❌ Cancel Order", elem_id="cancel", visible=False)
                track_btn = gr.Button("📦 Track Order", elem_id="track", visible=False)

        # Event listeners for the product page
        gen_btn.click(regenerate_story, [img_input, user_story_in, price_in],
                      [img_out, product_info_out, upi_btn, razorpay_btn])

        # Call helper functions directly, passing price_in as an input component
        upi_btn.click(buy_with_upi, inputs=[price_in],
                      outputs=[order_status, cancel_btn, track_btn, profile_display])
        razorpay_btn.click(buy_with_razorpay, inputs=[price_in],
                           outputs=[order_status, cancel_btn, track_btn, profile_display])

        cancel_btn.click(cancel_order, [], [order_status, cancel_btn, track_btn, profile_display])

        # Auto-check status every 5 seconds - This line caused the error and is removed.
        # demo.load(check_status, [], [order_status, cancel_btn, track_btn, profile_display], every=5)

    with gr.Tab("⭐ Reviews & Feedback"):
        feedback_in = gr.Textbox(label="Write your review")
        rating_in = gr.Slider(1, 5, step=1, label="Rating")
        feedback_out = gr.Textbox(interactive=False)
        feedback_btn = gr.Button("Submit Feedback")
        feedback_btn.click(collect_feedback, [feedback_in, rating_in], feedback_out)

demo.launch(share=True)      
