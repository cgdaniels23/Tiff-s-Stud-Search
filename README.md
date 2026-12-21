Tiff — AKC Blue Merle Frenchie Stud Search & DNA Compatibility

A single-page web application designed to showcase Tiff (an AKC-registered, DNA-profiled Blue Merle French Bulldog carrying recessive fluffy genetics) and screen potential stud pairings with real-time Mendelian DNA analysis.

Overview

Finding a safe, compatible stud for a blue merle French Bulldog requires strict genetic screening. This site pairs a boutique White & Blue Merle aesthetic with transparent pedigree verification, an automated safety gate against double-merle (M/M) pairings, and a built-in application tracker.

Key Features

Verified AKC Profile & Credentials

Registered Name: Tiff

Breed: French Bulldog (Female)

AKC Registration #: NP96304402 (Litter #NP963044)

AKC DNA Profile #: V40017095

Date of Birth: 03/28/2025

3-Generation Pedigree & Bloodline Spotlights

Full verified lineage from AKC Litter Certificate #NP963044 (Vansa's Theo × Vansa's Coco).

Highlights Jager Punk ("YOLO", NP60279402) and UK/international color lines (Curious Cuaroc, Kenxtwen Orb of the Night, Dinky Bells).

Interactive Stud DNA & Puppy Predictor

Evaluates M (Merle), L (L1/L4 Fluffy), D (Dilute), Co (Cocoa), B (Testable Chocolate), E (Cream), and A (Tan Points) loci.

Hard Safety Gates: Automatically disqualifies any Merle (M/m or M/M) stud to prevent double-merle health risks, and requires Full AKC Registration with breeding rights.

Health Clearances: Scores candidates on OFA Hips, Patellas, Cardiac, CAER Eye Exam, and 4-Panel DNA (JHC, DM, HUU, CMR1).

Includes theoretical litter ratio progress bars plus notes on CDA (Color Dilution Alopecia) and COI (inbreeding coefficient).

Potential Puppy Outcomes Gallery

Features the Tiff × Loki pairing spotlight alongside illustrative preview cards for Blue Merle Visual Fluffy, Lilac/Blue & Tan Fluffy, Blue Smooth-Coat, and Cream/Platinum Visual Fluffy outcomes.

Stud Application Form & Saved Candidates Dashboard

Captures contact info, AKC/DNA numbers, semen/AI logistics, and Stud Fee vs. Pick-of-the-Litter preferences.

Wired with optional Firebase (Firestore + Auth) persistence so inquiries can be reviewed, updated, and managed in real time. Falls back gracefully to preview mode when Firebase credentials are not provided.

Tech Stack

HTML5 (single-file architecture: index.html)

Tailwind CSS (via CDN)

Google Fonts: DM Sans & Cormorant Garamond

Font Awesome 6 icons

Vanilla JavaScript (ES Modules)

Firebase v11 (optional backend for persisting stud applications)

Getting Started & Customization

1. Local Preview

Clone the repository and open index.html directly in your browser (or use a local static server such as VS Code Live Server).

2. Replace Placeholder Images

Search index.html for placehold.co or the #puppy-gallery section to swap in your hosted photo of Tiff and any generated puppy outcome previews.

3. Optional: Connect Firebase Persistence

By default, the dashboard runs in preview mode with sample data. To enable live submissions and persistence, inject your Firebase configuration globals before the main module script runs:

<script>
  window.__app_id = "your-app-id";
  window.__firebase_config = JSON.stringify({
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT.appspot.com",
    messagingSenderId: "YOUR_SENDER_ID",
    appId: "YOUR_APP_ID"
  });
</script>


4. Deployment

Because the entire app lives in a single index.html file, it deploys with zero build step on:

GitHub Pages

Netlify

Cloudflare Pages

Privacy & Compliance Notes

Account Privacy: Internal AKC order/confirmation numbers and registration/application dates are intentionally omitted from the public site.

Trademark Notice: This is an independent breeding showcase and is not affiliated with or endorsed by the American Kennel Club. Avoid using official trademarked AKC seals/logos; link directly to the AKC Dog Lookup Tool instead.

AKC Color Transparency: While blue and merle French Bulldogs can be AKC-registered, those colors are disqualifications in AKC conformation show rings.

License

All rights reserved.
