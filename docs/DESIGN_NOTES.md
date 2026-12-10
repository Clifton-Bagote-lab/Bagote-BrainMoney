BrainMoney — Design Notes

1. Target Audience

BrainMoney is designed for students, young adults, and everyday earners managing allowances, part-time pay, or early career income in Philippine pesos (PHP). It is built for people who want calm, practical, and step-by-step financial guidance rather than get-rich-quick promises. Whether a visitor is starting their first weekly expense log or learning how to balance needs, wants, and savings, the site meets them at a beginner friendly pace.

2. Persuasive Goal

Visitors should believe that building steady money habits is achievable without extreme sacrifice and take action by starting a simple weekly habit such as logging daily expenses, setting a starter budget, or taking the financial quiz.

Persuasive elements used: Clear, low-friction calls to action (Start Learning Now, Open Budget Planner, Take Financial Quiz), realistic starter goals (such as tracking daily fares, food, and load or setting a manageable starter savings goal), social/practical framing around everyday peso scenarios, and calm, non-judgmental guidance that lowers the barrier to getting started.

3. Accessibility Self-Check

Perceivable — Navigation bar and text readability across screen sizes: A barrier occurred when a single-row navigation bar with many items risked clipping or feeling cramped on narrower viewports, and smaller/dense text could be harder for some visitors to read. The fix was keeping navigation items cleanly aligned without awkward wrapping or left-edge cutoffs, adding visible focus outlines and non-color link cues (underline), and providing a browser zoom tip (Ctrl/Cmd + + or pinch to zoom) so users can scale text comfortably.

Operable — Keyboard navigation and scrollable/sticky header controls: A barrier occurred where interactive links, buttons, form controls, and disclosure elements (<details>/<summary>) needed unmistakable focus states and single-row navigation needed to remain accessible without trapping or clipping controls on smaller screens. The fix was adding :focus-visible outlines (3px solid var(--accent-orange)) across interactive elements and ensuring navigation links stay reachable on narrow viewports with horizontal scroll support and responsive stacking breakpoints.

Understandable — Financial terms, starter checklist, and quiz feedback: A barrier occurred where financial concepts (such as needs vs. wants, emergency funds, and budgeting ratios like 50/30/20) could feel abstract or confusing to first-time budgeters. The fix was pairing short, plain-language explanations with concrete daily peso examples, a four-step Your First Week With BrainMoney starter checklist, and clear answer explanations in the financial quiz.

Robust — Semantic structure, native controls, and cross-device layout stability: A barrier occurred where custom-styled cards, progress bars, and multi-column layouts needed reliable markup and predictable CSS rules across browsers and screen widths. The fix was using semantic HTML landmarks and native elements (<header>, <nav>, <main>, <footer>, <details>, <summary>, <kbd>, and form labels/inputs) alongside responsive CSS grid/flexbox rules and CSS classes for progress widths rather than scattered inline styles.

4. Two Design Trade-offs

Single-row navigation bar vs. multi-row or hamburger menu: I chose to keep the main navigation items in a single horizontal row on desktop (with responsive adjustments on smaller viewports) rather than wrapping onto multiple rows or hiding everything behind a collapsed menu. What I gave up was extra horizontal breathing room when many links are present at medium widths. I made this trade-off for usability so visitors can see and jump directly between core tools and learning sections at a glance.

Lightweight CSS progress bars and structured cards vs. heavy chart libraries and decorative media: I chose clean CSS progress tracks, structured cards, and concise text/media rather than heavy external charting scripts or oversized decorative graphics. What I gave up was richer interactive data visualizations and extra visual ornamentation. I made this trade-off for efficiency and sustainability so pages stay fast, lightweight, and easy to maintain across devices.

5. Ethical Consideration

A key ethical consideration in BrainMoney is honest, realistic financial teaching without false promises or hidden data collection. Financial advice online often relies on exaggerated return claims, emotional messaging, or aggressive tracking. instead, BrainMoney sets realistic expectations ("no quick-rich promises"), avoids misleading claims, and keeps planning and learning transparent for the user.

6. Credits

Typography: Poppins font family https://fonts.googleapis.com/css2?family=Poppins

Text & Educational Copy: Written for BrainMoney:
“A budget is telling your money where to go instead of wondering where it went.” — John C. Maxwell
“Beware of little expenses; a small leak will sink a great ship.” — Benjamin Franklin
“The more you learn, the more you earn.” — Warren Buffett
“Do not save what is left after spending, but spend what is left after saving.” — Warren Buffett
“Debt is like any other trap, easy enough to get into, but hard enough to get out of.” — Henry Wheeler Shaw
“Small daily improvements over time lead to stunning results.” — Robin Sharma
“Tell me and I forget. Teach me and I remember. Involve me and I learn.” — Benjamin Franklin

Images:
Instructions on how to save money and make savings piggy bank surrounded by financial advice cutting unnecessary expenses planning budgets and building emergency savings strategies for saving [Photograph]. (n.d.). Vecteezy. http://vecteezy.com/photo/66636053-instructions-on-how-to-save-money-and-make-savings-piggy-bank-surrounded-by-financial-advice-cutting-unnecessary-expenses-planning-budgets-and-building-emergency-savings-strategies-for-saving
Long-term savings piggy bank with cash, calculator, and notebooks [Photograph]. (n.d.). [Image Source / Website] https://www.pnbmetlife.com/articles/savings/5-important-things-to-consider-when-investing-in-a-long-term-savings-plan.html
Overhead view of hands brainstorming around a light bulb and "Learn" sketch [Illustration]. (n.d.). [Image Source / Website] https://www.greatplacetowork.com/resources/blog/new-year-new-things-to-learn-dare-yourself
Piggy bank wrapped in holiday lights [Photograph]. (n.d.). [Image Source / Website] https://www.sunlife.com.ph/en/life-goals/grow-your-money/money-management-tips-to-spend-your-christmas-bonus-wisely/
Reusable water bottle versus disposable plastic bottles graphic [Graphic]. (n.d.). [Image Source / Website] https://splashbelize.com/small-choices-big-impact-we-can-all-help-protect-our-environment/
[Video title] [Video]. (n.d.). Facebook Watch. https://www.facebook.com/watch/?v=704025693898658
Woman using smartphone at desk with piggy bank and laptop [Photograph]. (n.d.). [Image Source / Website] https://www.mindanaotimes.com.ph/tag/low-risk-investments/
Carl, V. O. (n.d.). The 48 laws of money: Master the secret to wealth and financial freedom (48 laws of living – psychology of money). [Publisher Name]. https://www.amazon.com/dp/1965849121?lv=shuf&channelId=500&plpRedirect=mhFallback
Community West Credit Union. (2024, September 4). Your ultimate guide to holiday budgeting [Blog post]. https://www.communitywestcu.org/guide-to-holiday-spending/
designer491. (2018, August 27). Longterm savings written on a piggy bank (Stock photo ID 1025427002) [Photograph]. iStock. https://www.istockphoto.com/photo/long-term-savings-written-on-a-piggy-bank-gm1025427002-275076289
Henricks, M. (2026, September 24). Thrift savings plans vs. 401(k) plans. SmartAsset. https://smartasset.com/retirement/thrift-savings-plan-vs-401k
Internal Audit Service, De La Salle University – Dasmariñas. (n.d.). Track every peso! [Graphic]. [Source URL]
Magnuson, L. (2018, September 23). Do you know about the 48-hour rule? SalesPop. https://salespop.net/sales-professionals/do-you-know-about-the-48-hour-rule/
Rawpixel.com. (2016, February 5). Learn learning education knowledge wisdom studying concept [Photograph]. Shutterstock. https://www.shutterstock.com/image-photo/learn-learning-education-knowledge-wisdom-studying-372270265
Texas Tech University Personal Financial Planning Department. (2015). Test your money IQ. The Dallas Morning News. https://interactives.dallasnews.com/2015/moneyIQquiz/
trifonsonbroad. (n.d.). Warning: Please be aware there are always scammers online [Post]. Facebook. https://www.facebook.com/trifonsonbroad/posts/warning-please-be-aware-there-are-always-scammers-online-our-business-page-gets/1612269030918363/
Vista Residences. (2023, April 2). How to build your emergency funds this 2023 [Blog post]. https://www.vistaresidences.com.ph/blog/the-ultimate-guide-to-building-your-emergency-funds

Audio & Video:
GoHenry. (n.d.). Spending choices: Needs vs. wants and how to prioritise. YouTube. https://youtu.be/OKSSzmc6x1U
Pinay Investor. (n.d.). Budgeting for beginners: Paano mag-budget ng pera. YouTube. https://youtu.be/GjsbWYchK7w
Chinkee Tan. (n.d.). Iponaryo tips: 7 practical tips to save up for emergency fund. YouTube. https://youtu.be/z_1-ZXyhnlU
Celoso, G. (n.d.). Talo ang pera mo sa inflation?! Here's where Filipinos should invest. YouTube. https://youtu.be/eAJvawCsKpo