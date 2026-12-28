# Facebook Ads, iOS 14 Changes & Ecommerce Data: How Appleâs ATT & IDFA Update Affects Advertising

Facebook Ads, iOS 14 Changes & Ecommerce Data: How Apple’s ATT & IDFA Update Affects Advertising

by Taylor Holiday

Dec. 27 2022

Apple’s iOS 14.5 update has arrived. And with it, a flood of changes to Facebook Ads Manager.

Not to mention … uncertainty, confusion, and fear.

This article contains everything we know about the new iOS changes — as well as their impact on Facebook advertising and ecommerce trends. But, let’s cut to the chase …

Jump Straight to the Action, or …

Sign-up to get weekly data drops straight to your inbox + our full iOS 14 & Facebook Ads Cheat-Sheet Guide ⤵️

Data on the State of Ecommerce & Online Advertising

As an index, we’ve compiled data from ~200 ecommerce brands totaling +$5.9 billion in online revenue over the last two years.

Those businesses are drawn from Statlas — our proprietary ecommerce growth tool; they represent Common Thread Collective (CTC) clients, ADmission members, and Statlas users.

All metrics have been standardized to Facebook’s default attribution.

Big Picture: Year-over-Year

For clarity, the following charts represent trailing 12-month YoY data. Each metric is also calculated for the three months before iOS 14.5’s release (Feb.–Apr. 2021), and three months after (July–Sept. 2021), excluding May and June 2021 to account for iOS 14.5’s rollout.

Average Facebook Reported ROAS

Facebook ROAS 2021–22: 2.34
Facebook ROAS 2022–23: 2.14
Facebook ROAS YoY %-change: -8.66%

iOS 14.5 Effect on Facebook Reported ROAS

Pre-iOS Facebook ROAS (Feb.–Apr. 2021): 3.13
Post-iOS Facebook ROAS (July–Sept. 2021): 1.93
Pre vs Post Facebook ROAS %-change: -38.41%

Average Marketing Efficiency Rating (MER)

MER = total revenue ÷ total ad spend; often referred to as “blended” ROAS.

MER 2021–22: 5.45
MER 2022–23: 5.11
MER YoY %-change: -6.25%

iOS 14.5 Effect on Marketing Efficiency Rating

Pre-iOS MER (Feb.–Apr. 2021): 5.87
Post-iOS MER (July–Sept. 2021): 5.38
Pre vs Post MER %-change: -8.35%

Average Weekly Facebook Spend per Account

Facebook Spend 2021–22: $14,692
Facebook Spend 2022–23: $16,584
Facebook Spend YoY %-change: +12.88%

iOS 14.5 Effect on Weekly Facebook Spend

Pre-iOS Spend (Feb.–Apr. 2021): $13,313
Post-iOS Spend (July–Sept. 2021): $13,808
Pre vs Post Spend %-change: +3.71%

Average Facebook CPM (Cost per 1k impressions)

Facebook CPMs 2021–22: $13.38
Facebook CPMs 2022–23: $13.95
Facebook CPMs YoY %-change: +4.32%

iOS 14.5 Effect on Facebook CPMs

Pre-iOS CPMs (Feb.–Apr. 2021): $11.60
Post-iOS CPMs (July–Sept. 2021): $12.85
Pre vs Post CPMs %-change: +10.75%

Average Weekly Ecommerce Revenue

Revenue 2021–22: $157,309
Revenue 2022–23: $174,681
Revenue YoY %-change: +11.04%

iOS 14.5 Effect on Average Weekly Ecommerce Revenue

Pre-iOS Revenue (Feb.–Apr. 2021): $147,711
Post-iOS Revenue (July–Sept. 2021): $147,978
Pre vs Post Revenue %-change: +0.18%

Immediate Context: Monthly

Comparing daily averages for the last four weeks year-over-year (YoY) …

Facebook Spend: -11.71%
Facebook CPM: -13.78%
Facebook Revenue: +1.70%
Facebook Conversion Rate: +4.20%
Facebook ROAS: +19.07%
Google CPC: -15.23%
Google ROAS: -13.36%
Marketing Efficiency Rating: +9.87%
Total Ecommerce Revenue: +19.96%
Average Order Value: -1.48%
         
Summary of iOS 14, Privacy Updates & Facebook

As of early May, Apple users on all mobile devices are receiving the App Tracking Transparency (ATT) Prompt — giving them the choice to opt-in or opt-out of data tracking.

Before this update, the Pixel could directly connect Facebook users’ app-to-onsite activity — in other words, actions on Facebook with actions on a business’s website.

Now, Facebook’s data, attribution, and tracking will be severely limited.

Data
Then: Facebook could connect users’ in-app ad views (impressions) to off-app activity — like visits, add-to-carts, purchases, etc.
Now: iOS 14.5 users will be opted out by default from Facebook’s ability to connect, report, and optimize that activity

Attribution
Then: Facebook’s window was set to 28-d click + 1-d view; purchases and ROAS were recorded backwards to day-of impression
Now: Limited to 7-d click + 1-d view; purchases and ROAS are recorded on the day-of conversion; goodbye, delayed attribution
 
Tracking
Then: Facebook’s Pixel could track — and therefore, optimize for — as many default or custom events as you wanted
Now: Only eight manually selected events can be tracked; users who opt-out of ATT are limited to just the top-prioritized event

What You Need to Do as an Ecommerce Brand to Optimize Post Apple’s iOS 14
1. Verify Your Domain in Facebook Business Manager

Verifying your domain is the first, most-immediate, and most-pressing step.

It’s so critical, I created a video walkthrough on exactly how to go through the verification process yourself:

Enter your Facebook Business Manager Settings
On the left-hand menu, expand Brand Safety > Domains
Select your domain from the available list or click “Add” if it doesn’t automatically populate

Follow any of the three verification processes — DNS Verification, HTML File Upload, or Meta-tag Verification
For simplicity, select the Meta-tag Verification tab and copy <meta name="…" /> by clicking the text
Open your Shopify admin and go: Online Store > Themes > Actions > Edit Code

Within Layout, open theme.liquid, search for <head>, and anywhere before </head> … paste the <meta name="…" /> text from Facebook
Save the theme, return to Facebook, refresh, and (lastly) click “Verify”
Two notes about error messages …

First, if you don’t use the Meta-tag method inside Shopify and verification fails, ensure that you’ve set it “at the effective top level domain plus one (eTLD+1 ).”

Second, you might also get an error related to your Facebook Pixel. For now, you can ignore this message as the rollover to Event Manager and Business Manager continue. For our own sites, this error resolved itself with a day of verifying.

2. Set Up & Prioritize Aggregated Events Management

In total, Facebook will be limited to eight conversion events for each domain. Those events will be ranked manually within Ads Manager: that is, prioritized for tracking and optimization.

For users that opt-out of ATT, Facebook can only track the highest priority event. Even for users that opt-in, you’ll still be limited to eight.

Here’s how to configure your Aggregated Events Management …

Under Shortcuts in Facebook Ads Manager, click Events Manager

Select your Pixel and go to the Aggregated Event Measurement tab; click Configure Web Events

Hit the dropdown for your site

Prioritize your events and enable Value Optimization; for our brands as well as our clients, we’re ordering events — (1) Purchase, (2) Initiate Checkout, (3) Add to Cart, (4) View Content, and then any custom conversions

Follow the above hierarchy or adjust as needed

Lastly, ensure your product catalog feed for DPAs (Dynamic Product Ads) is set-up correctly and prepare for management through one conversion event per catalog.

3. Integrate Facebook’s Conversion API (CAPI) with Your Shopify Store
Log into Shopify and navigate to the Facebook channel within the App Store; click “Add app”

You’ll be redirected to your Apps page inside Shopify; click “Add sales channel”

Connect Facebook CAPI from within the Facebook Sales Channel by clicking “Continue setup” under Facebook Marketing

Connect your personal Facebook account or the account of someone with Admin permissions to your Facebook Ads Manager and Page

Follow the Facebook prompts until a green checkmark appears next to Facebook account ✅

Through the remaining drop-downs, connect your …

Business Manager account

Ad account

And Facebook Page

Under Data sharing, choose the “Maximum” option which includes Conversions API (CAPI). Select the Facebook Pixel that matches the account you’re using. Note: be sure to match the name and ID number.

Click “Accept” and “Finish setup”

Validate your setup by …

Option one: running a test within Facebook’s Data Sources > Test Events > Test Server Events.

Option two: monitoring Purchase activity within the Overview.

There are no negative effects to adding the Shopify Conversions API. It will be deduped (de-duplicated) with your regular pixel events and not cause any over reporting. It will simply provide a “lift” in purchase events that we wouldn’t normally see because of ad blockers.

4. Establish Your Own Historical Attribution Benchmark

Already, the ecommerce world was preparing for the end of Facebook’s 28-day attribution window. iOS 14 has pressed home the need to collect, store, and evaluate existing data all the more.

To understand the historical impact of your ads, you’ll need to use a program like Supermetics to import 1-day, 7-day, and 28-day campaign performance into a Google Sheet. Note: This will only apply to pre-iOS-14 time periods and you can no longer access that data directly through Ads Manager’s breakdown.

In addition, you’ll need to anchor that data in a source unaffected by Facebook’s changes. We’ve chosen Google Analytics’ last-click attribution.

Google Analytics data does not rely on Facebook’s new attribution window and ads tracking. However — because Google Analytics can only measure last-click by UTMs — you’ll see lower ROAS than Facebook’s previous 28-day default.

To adjust targets, we’ve pulled month-by-month 2020 data from Google Analytics and Facebook for all of our clients as well as our in-house brands.

To help you do the same, we’ve replicated that template and created a video tutorial …
Access the Facebook + Google Analytics Template and video instructions
5. Invest Now (Not Later) in Retention & DTC Diversification

We’ve covered diversification before. Always with a warning.

Typically, what ecommerce owners and marketers mean is: “Let’s find a channel that generates the same or better returns than Facebook and Instagram at the same or better volume.”

To be blunt, such channels don’t exist.

For years, Facebook’s Pixel has sat on virtually every ecommerce storefront online. That data is Facebook’s moat. Not monthly active users, not usage time, not ad creative; data.

iOS 14’s privacy update may finally signal an end to Facebook’s hegemony.

That doesn’t mean a wholesale shift in customer acquisition costs. It does mean the dog days of customer retention, Google, and DTC’s hesitancy toward Amazon are over.

In anticipation of mounting third-party data restrictions …

First, the almighty email just got a whole hell of a lot more almighty. As did first-party data collection.

With retargeting audiences suffering the most, prioritize onsite contact capture (pop-ups), ecommerce email marketing, and customer lifetime value. Community cannot be a buzzword but instead should connect your brand to social causes your customers care about.

Second, demand-generating opportunities on Google — including Google Shopping, Google Ads, and YouTube prospecting — must be as aggressively pursued as demand capture.

The same can be said for other ad platforms, though none are immune from the challenges iOS 14 (see Pinterest, Snap, and TikTok’s statements on Apple’s IDFA Guidelines in the resource at the end of this article).

Third, knee-jerk reticence toward Amazon ought to be reevaluated by DTC operators.

Closing Questions on the Future of Facebook Ad Performance

As we look to the future, we’ve set our sights on answering a handful of questions.

Will broad audiences still perform?
Will data collection hurt lookalike audiences?
Will cost controls (caps) be effected?
Will splitting out remarketing audiences work?
Will DPAs function and be worth using?
Will delivery between Android vs Apple shift?
Will landing pages be the digital marketing default?

As always, we’ll share our learning as it develops.

Be sure to check back on this article or sign up to get weekly data drops on every metric. That’ll add you to our data-only email list (so you won’t miss a single update).

In the end, the final protection comes from the nature of Facebook and the nature of humans.

Driven by supply-and-demand — if performance dwindles, so does price. The system itself is built to require equilibrium.

Less success translates into less spend. Less spend, lower CPMs. Lower CPMs, lower cost per acquisition. And lower costs should drive the platform back into balance.

Visibility could certainly suffer, especially visibility within Facebook Ads Manager. But, Facebook reporting is not the end-all, be-all of your business. At least, it shouldn’t be.

Are these uncertain times? Yes. Is the sky falling? No.

(After all, despite the challenges, people with iPhones are still using Facebook and Instagram, still shopping, and still buying. No prompt, no missing data, will change fundamental human behaviors.)

Interested in the history and technical side? Keep reading, we have you covered …
What Is Apple’s iOS 14 Privacy and Data Use Update?

Just when 2020 seemed put to bed — and 2021’s ecommerce future beamed bright — enter … back-to-back days of full-page ads from the world’s sixth-most-valuable company targeting the third-most-valuable:

Above: Facebook’s newspaper ads attacking Apple’s iOS 14 privacy changes; Below: The Verge, Adweek, Bloomberg & The New York Times

For ecommerce businesses whose growth strategies hinge on direct-to-consumer relationships, the crux of the matter isn’t so much politics and PR; but rather, performance.

If we’re tracking correctly (pun intended), iOS 14’s new privacy policy will dramatically affect app developers’ ability to measure and monetize advertising strategies as well as “those that optimize, target, and report on web events.”

How severely this will impact the Facebook Pixel remains to be seen. Especially the relationship between in-app activity on iOS devices and onsite activity by shoppers.

In short, the controversy surrounds three acronyms:

IDFA
SKAd Network
ATT
Identifier for Advertisers (IDFA)

First, Identifier for Advertisers (IDFA) is a unique Apple ID assigned to every device that persists across a user’s applications. On Android devices, it’s known as the Google Play Services ID (GPS ADID). Both are brand-specific subsets of MAIDs (Mobile Advertising Identifiers).

Think of IDFAs as the user-to-app equivalents of cookies-to-browsers or pixels-to-shoppers. On Apple devices, IDFAs track, target, and personalize in-app advertising.

SKAd Network

Second, SKAd Network refers to how Apple’s SDK (software development kit) — the set of tools governing how mobile apps get created, run, and managed — interacts with advertising. Once iOS 14’s privacy updates go into effect, app installs as the result of in-app advertising will be mediated by Apple’s SKAd Network.

That’s a mouthful. Luckily, it applies predominately to application developers and not ecommerce or social-media advertisers.

Moving forward, the SKAd Network will provide click-through attribution for Publisher ID, Campaign ID, and Conversion Value (set by the advertiser). It will exclude view-through attribution for apps as well as click-through attribution for browser, email, and non-in-app ads.

As a result, Facebook will have significantly less insight into the apps its audience installs and runs. By extension, so will business owners and marketers.

App Tracking Transparency (ATT)

Third, App Tracking Transparency (ATT) — or, “AppTrackingTransparency Framework” — is a new and universal prompt that will appear on all apps to all iOS users.

For ecommerce business, ATT lies at the heart of the issue.

Apple’s “User Privacy & Data”

Examples of tracking include, but are not limited to:

Displaying targeted advertisements in your app based on user data collected from apps and websites owned by other companies.
Sharing device location data or email lists with a data broker.
Sharing a list of emails, advertising IDs, or other IDs with a third-party advertising network that uses that information to retarget those users in other developers’ apps or to find similar users.
Placing a third-party SDK in your app that combines user data from your app with user data from other developers’ apps to target advertising or measure advertising efficiency, even if you don’t use the SDK for these purposes. For example, using an analytics SDK that repurposes the data it collects from your app to enable targeted advertising in other developers’ apps.

The following use cases are not considered conversion tracking, and do not require user permission through the AppTrackingTransparency framework:

When user or device data from your app is linked to third-party data solely on the user’s device and is not sent off the device in a way that can identify the user or device.
When the data broker with whom you share data uses the data solely for fraud detection, fraud prevention, or security purposes, and solely on your behalf. For example, using a data broker solely to prevent credit card fraud.
How Will iOS 14’s New Policy Affect Facebook Ad Campaigns & Ad Sets?

In late Apr., iOS Apps that collect data for “personalized advertising” began displaying Apple’s ATT prompt. This is an additional layer of privacy atop the current settings:

When a similar prompt was introduced by iOS 13 regarding geographic information, opt-in rates to allow sharing “with apps when they’re not in use” plummeted from 100% to below 50%.

Facebook’s statements reflect similar projections: “In testing we’ve seen more than a 50% drop in Audience Network publisher revenue”; and, “Our studies show, without personalized ads powered by their own data, small businesses could see a cut of over 60% of website sales from ads.”

In context, it’s crucial to point out that Facebook’s figures are preliminary estimates that may mix ecommerce with SDK implications (i.e., app revenue).

Equally unknown, is how hyperbolic Facebook is being to drum up fear in a PR war to make Apple the enemy.



RESOURCE ON IOS 14 AND ECOMMERCE
Our Stance on Apple’s iOS 14 Policy Requirements and Guidance to Help You Plan; Jan. 7, 2021 by Facebook (Webinar)
Preparing Our Partners for iOS 14: Mobile Web Advertising; Dec. 16, 2020 by Facebook for Developers
User Privacy and Data Use (iOS 14); June-Nov. 2020 by Apple
Speaking Up for Small Businesses; Dec. 16, 2020 by Dan Levy (VP Ads and Business Products)
Preparing Our Partners for iOS 14; Aug. 26, 2020 by Facebook
Small Businesses Deserve to Be Heard (Microsite); by Facebook
Apple’s IDFA Guidelines from TikTok; updated Dec. 2020
Impact of iOS 14 on Facebook Advertisers; Dec. 16, 2020 by Jon Loomer (Heavy Hitters Club)
Preparing For iOS14’s Impact on Facebook Ads (Docsend, Gated); Dec. 31, 2020 by Nick Shackelford
Exclusive Access to the DTC Metrics that Matter Most

27 Key Metrics, Updated Weekly

From store CAC to Facebook ROAS, the DTC Index contains charts tracking year-over-year data points from all parts of the funnel.

SUBSCRIBE NOW
READY FOR A PLAN
YOUR WHOLE TEAM
CAN EXECUTE AGAINST?
Name
Email
Phone
Business name
Website URL
Annual Ecommerce Revenue
Please select
Less than $1M
$1M — $10M
$10M — $50M
$50M — $100M
More than $100M
How did you hear about us?
Please select
Twitter
Google
Email newsletter
YouTube
Linkedin
Common Thread employee
Industry partner referral
Podcast
AI Referral
Other
Anything else we should know?
Jan. 21st, 2027 — TikTok Shop Bootcamp tickets on sale now!
Learn more →
🍪  This website uses cookies to improve your experience.

Please confirm the selection by clicking on the button above.
