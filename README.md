# FSOP local preview

Open index.html in a browser or publish it as a static site. No build step is required.

GitHub Pages: create a public repository, upload index.html to main, open Settings > Pages, select Deploy from a branch > main > /(root) > Save. The site address appears in Pages once deployed.

This preview is a single-browser prototype, not a shared account system. The player directory, RSVP records, tournament, and standings are stored in localStorage. A monitor tab on the same browser and origin reads the same state. Keep the host tab open during play. Data is not shared between different devices or browser profiles. Invitation buttons open the device's email composer, and RSVP is entered by the host. Do not use it as the only record of real results; export backups. There is no cloud database, account authentication, automatic email, or server-side access control yet. Never commit actual player details or secrets to a public repository.

Assumptions: dealer fee is charged per initial entry, re-buy price equals the buy-in, each re-buy adds a starting stack, ranks use unique seated players, and a one-player event has a 100% payout. More than 20 players uses the 16–20 payout tier provisionally. Penny rounding remainder goes to first place. Color-up and final re-buy notes appear at the appropriate levels; color-ups do not automatically change the total chip value. Starting stack distribution reference is fixed to the supplied 2,000 chip stack. No payment processing is provided.

For a shared version, use a hosted authentication/database service such as Supabase with row-level access policies and a properly authorized email integration. The static preview does not implement these services.
