<html>
<body>
<!--StartFragment--><html><head></head><body>

Field | Details
-- | --
Document ID | CSD-2025-001
Discord post | (paste forum thread URL)
Reported by (SA) | (SA name) · YYYY-MM-DD
Resolved by (Engineer) | (Engineer name) · YYYY-MM-DD
Status | Resolved
Type | Config / Data


<hr>
<h2>For Solution Analysts</h2>
<h3>What is this concern about?</h3>
<p>A customer requested two things: (1) their website, which currently shows a <strong>Cancelled</strong> status, needs to be changed to <strong>Unpublished</strong> so they can republish it themselves, and (2) a new WCO coupon code needs to be generated for their account. At the moment, SAs cannot change website statuses directly — this goes to engineering. Coupon regeneration also goes through engineering for now.</p>
<blockquote>
<p><strong>Note:</strong> A future admin dashboard update will let SAs handle status changes directly. This document will be updated when that's available.</p>
</blockquote>
<hr>
<h3>How to recognize this concern again</h3>
<p>The customer or SA will typically say something like:</p>
<ul>
<li><em>"The site is cancelled and we need to republish it"</em></li>
<li><em>"Can you change the status back so the customer can go live again?"</em></li>
<li><em>"The coupon is no longer working, can you generate a new one?"</em></li>
</ul>
<p>What to look for in the Discord post:</p>
<ul>
<li>A <strong>website UID or ID</strong> is provided</li>
<li>A <strong>WCO UID</strong> and/or <strong>Member UID</strong> is provided</li>
<li>The words "cancelled", "unpublish", or "republish" appear</li>
<li>A coupon regeneration is mentioned alongside (these two are often requested together)</li>
</ul>
<hr>
<h3>What an SA can check or try first</h3>
<p>Before escalating to engineering, gather and confirm the following — this speeds up the engineer's work significantly:</p>
<ol>
<li><strong>Confirm the details are complete.</strong> The post should include: WCO UID, WCO email, Member UID, Member email, and website ID. If any are missing, go back to the customer before escalating.</li>
<li><strong>Note what the customer says the current status is.</strong> Is it "Cancelled"? "Suspended"? The engineer will verify, but knowing what the customer believes helps.</li>
<li><strong>For the coupon request:</strong> Ask the customer if they've already tried to redeem the existing coupon, or if it was never used. This context helps the engineer decide whether to delete and regenerate.</li>
</ol>
<p>Once you have all the above, escalate to engineering with the full details.</p>
<blockquote>
<p><strong>Important:</strong> Do not promise the customer a specific timeline until engineering has verified the status. The actual status in the system might differ from what the customer expects (see engineer notes below).</p>
</blockquote>
<hr>
<h3>What was the outcome?</h3>
<p><em>(Fill this in after resolution.)</em></p>
<p>The website status was updated from Cancelled to Unpublished, allowing the customer to republish on their end. A new WCO coupon code was generated and provided to the SA to relay to the customer. The old coupon was deleted prior to generating the new one.</p>
<hr>
&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Engineer details&lt;/strong&gt; — click to expand&lt;/summary&gt;
<hr>
<h2>For Engineers</h2>
<h3>Requirements &amp; context</h3>
<ul>
<li>Access to the <strong>migration tool</strong> (note: status changes use this tool for now — a dedicated tool is pending)</li>
<li>Access to the <strong>admin dashboard</strong> (for coupon generation)</li>
<li>Access to <strong>Stripe</strong> (if webhook verification is needed)</li>
<li>The following must be provided by the SA before starting:
<ul>
<li>WCO UID</li>
<li>WCO email address</li>
<li>Member UID</li>
<li>Member email address</li>
<li>Website ID</li>
</ul>
</li>
</ul>
<hr>
<h3>Decision tree — read before touching anything</h3>
<p>This request has multiple possible paths depending on what you find. Do not assume the customer's reported status is accurate — always verify first.</p>
<pre><code>Customer says: "Site is Cancelled, please change to Unpublished"
│
├─ Verify actual site status in the system
│   │
│   ├─ Status is CANCELLED ──────────────────────────────────────────────┐
│   │                                                                     │
│   │   → Proceed: use migration tool to update status to Unpublished     │
│   │   → Verify change applied correctly                                 │
│   │   → Proceed to WCO coupon section below (if also requested)        │
│   │                                                                     │
│   └─ Status is SUSPENDED (webhook likely didn't run as expected)       │
│       │                                                                 │
│       ├─ Go to Stripe → find the subscription for this site            │
│       │   │                                                             │
│       │   ├─ Webhook still exists in Stripe                            │
│       │   │   → Resend the webhook                                     │
│       │   │   → If resend successful → use migration tool to update    │
│       │   │   → Verify status updated correctly                        │
│       │   │                                                             │
│       │   └─ Webhook no longer exists in Stripe                        │
│       │       → Proceed directly: use migration tool to update status   │
│       │       → Verify status updated correctly                        │
│       │                                                                 │
│       └─ (Special case) Request is Suspended → Unpublished             │
│           → Do NOT proceed with status change                          │
│           → Go back to SA: customer must settle the outstanding        │
│             invoice first. Payment triggers automatic status update.    │

</code></pre>
<hr>
<h3>WCO coupon regeneration</h3>
<p>Only proceed with this after the status issue above is resolved (if both were requested).</p>
<ol>
<li>Look up the existing coupon using the <strong>WCO UID</strong> provided.</li>
<li>Check if the existing coupon has been <strong>redeemed</strong>.
<ul>
<li>If <strong>redeemed:</strong> delete the old coupon, then go to the admin dashboard to generate a new one.</li>
<li>If <strong>not redeemed:</strong> confirm with the SA whether the customer still wants a new one — it may be unnecessary.</li>
</ul>
</li>
<li>Provide the new coupon code to the SA to relay to the customer.</li>
</ol>
<hr>
<h3>Verification &amp; side effects</h3>
<ul>
<li>Confirm the website status reflects <strong>Unpublished</strong> in the system after the migration tool update.</li>
<li>Confirm the customer (via SA) is able to see the republish option on their end.</li>
<li>Confirm the new coupon appears correctly in the admin dashboard.</li>
<li>No known side effects for either action when performed correctly.</li>
</ul>
<hr>
<h3>Follow-up / preventive action</h3>
<ul>
<li>A dedicated status-change tool (separate from the migration tool) is planned — track in issue tracker to avoid continued confusion.</li>
<li>Future admin dashboard update will give SAs direct ability to change status — document should be updated when live.</li>
<li><em>(Link to issue tracker ticket here)</em></li>
</ul>
<hr>
&lt;/details&gt;</body></html><!--EndFragment-->
</body>
</html>