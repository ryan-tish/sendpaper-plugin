# Sendpaper

Print and mail real postcards and letters to US addresses, including USPS Certified Mail with tracking.

Ask in plain words, for example: "Mail a thank-you postcard to Dana Kim, 12 Oak St, Austin TX 78701." The `send-mail` skill confirms the addresses, creates the order, shows the exact print preview and asks you before paying.

Tools: `get_pricing`, `create_postcard`, `create_letter`, `pay_order`, `get_order`, `cancel_order`. The plugin holds no secrets, and the Sendpaper server needs no sign-in.

Money moves only with your approval: a one-time Stripe Link payment you approve for that amount, or a checkout page you pay yourself. A person reviews every piece before it is printed.

License: MIT
