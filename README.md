# Snap & Sort — ReadMe
Team 20 · Second Nature
Angelina Zeng, Aditi Bande, Bhavana Chemuturi, Mohit Kansara

## Live app (no install needed)
https://second-nature-fx7w.onrender.com

- Open the link on a phone. No account, login or test credentials are needed.
- Supported: iOS 16+ (Safari) or Android 10+ (Chrome). On a computer, use Chrome with the
  device toolbar turned on (F12, then the phone icon) or a narrow window.
- The app is hosted on a free plan. If no one has used it for about 15 minutes, the first load
  can take 30–60 seconds while it wakes up.
- GitHub: https://github.com/angelinazeng/Second-Nature

## What Snap & Sort does
Snap & Sort is a mobile-first web app that helps people sort household items correctly. Users
take a photo of an item to learn which bin it goes in and why, ask the community when the app
isn't sure, and build a household guide they can share.

- frontend/: React + Vite app (Snap & Sort UI designed in Figma)
- backend/: FastAPI server + PyTorch CNN that classifies photos of items

## What changed in DP6
We fixed the most-reported heuristic violations from the peer evaluations:

1. City and local rules: City in Profile is now a dropdown of supported cities (Dallas,
   Richardson, Plano), shared with the Ask form's city tags. Answers are labeled as general
   guidance for the area instead of promising city-specific rules. The demo area moved from
   Portland to the Dallas area.
2. Unsure scan: The confusing "57% sure" text was replaced with plain wording, photo tips and a
   Retake this photo button. An "Is it one of these?" row shows the model's top guesses; tapping
   one opens a small pop-up with that material's bin and why, labeled "You picked this," with
   Save to My Guide.
3. Results hidden behind the tab bar: After a scan, the answer scrolls into view. Buttons such as
   Post question now clear the tab bar, the header and tab bar are solid, and reply cards wrap
   to fit the screen.
4. Unlabeled "+" button: Removed from the Community tab, since it repeated "Ask a sorting
   question" and "Share a story or tip."
5. Duplicate back button: The extra "‹ Community" link was removed from the Ask screen; the header
   back arrow matches every other screen.
6. Duplicate share button and "Group by bin" label: My Guide now has one "Share guide with family"
   button, and the "Group by bin" label stays the same, with its highlight showing whether it's on.

## Task 1: Find out where an item goes
The Snap screen sends a photo to POST /api/classify. A ResNet-18 CNN, fine-tuned on TrashNet
(https://huggingface.co/datasets/garythung/trashnet; cardboard, glass, metal, paper, plastic,
trash), returns the item, the bin, and a "why" explanation.

- Confident result (80% or higher): the answer card shows the bin, why, a general-guidance note,
  and Save to My Guide.
- Unsure result (under 80%): the card says what the item might be, shows "Is it one of these?"
  buttons for the top guesses, photo tips, Ask the community and Retake this photo.

## Task 2: Resolve an item the app can't settle
- From an unsure scan, Ask the community opens a question with the scan photo and the model's
  best guess filled in. Questions can also be started from the Community tab
  (Ask a sorting question), with a photo picked there.
- Posting saves the question to the backend. Three sample neighbor replies (one waste educator,
  two neighbors) arrive about 3, 7 and 12 seconds later. They are pre-written in
  backend/app/neighbor_replies.py, picked by the "What do you think it is?" answer, and disagree
  a little on purpose so there is something to compare.
- The question page has a Compare answers card that groups replies by the bin they suggest.
  Replies can be sorted by most helpful or newest, marked helpful, and answered.
- Save to My Guide on a reply adds the item and reply text (as a household tip) to My Guide and
  marks the question resolved.

## Task 3: Build a household guide and teach others
- My Guide collects saved answers from scans and community replies. It stays saved in the
  browser after a reload. "Group by bin" groups items by bin. Tap an item to see why it goes
  there, add a household tip, remove it, or Teach others (opens a tip post for that item).
  Review gaps lists materials not in the guide yet.
- Share guide with family saves the guide to the backend and copies a link (/?guide=<id>).
  Anyone who opens it sees a read-only guide and can add those items to their own guide.
- Community shows stories and tips. Posts can have a photo and an attached guide. People can
  mark posts helpful and reply.

## Run it locally (optional)

### Requirements
- Python 3.10+
- Node 20.19+ or 22.12+

You need two terminals: one for the backend, one for the frontend.

### 1. Backend (terminal 1)
cd backend
pip install -r requirements.txt

The trained model (backend/models/classifier.pt) is not stored in git, so train it once
(about 10–15 minutes on a CPU). Download the dataset, then train:

curl -L -o trashnet.zip https://huggingface.co/datasets/garythung/trashnet/resolve/main/dataset-resized.zip
python -c "import zipfile; zipfile.ZipFile('trashnet.zip').extractall('trashnet')"
python ml/train.py --data trashnet/dataset-resized

On Windows, use curl.exe instead of curl in the first command.

This prints validation accuracy per epoch and a final test accuracy (about 91%), and writes
models/classifier.pt and models/metrics.json. Then start the API:

python -m uvicorn app.main:app --port 8000

Wait for "Application startup complete". Check it at http://localhost:8000/api/health.

### 2. Frontend (terminal 2)
cd frontend
npm install
npm run dev

Open http://localhost:8443. The dev server sends /api requests to the backend on port 8000, so
the backend must be running for photos to be classified. Use your browser's device toolbar (F12)
or a narrow window, since the app is laid out for a phone.

For a production build, run npm run build in frontend/.

## Try it
1. Snap: tap Snap or choose a photo and pick a photo of a bottle, can, cardboard or paper.
   A blurry or unusual photo shows the "We're not totally sure" card; tap one of the guesses.
2. Community: tap Ask the community, post the question, wait for replies, compare them and
   save one to My Guide.
3. My Guide: open a saved item, add a household tip, then tap Share guide with family.

## Known limitations
- The model only knows six materials and was trained on clean, single-item photos, so accuracy
  on cluttered real-world photos is lower.
- Answers are general guidance; they do not change by city. Local rules can differ.
- Neighbor replies are pre-written samples, not real users.
- There are no user accounts, so users can't delete or edit their own posts.
- On the hosted site, community posts, questions and shared guide links reset when the server
  restarts or redeploys. My Guide items are saved in each browser and stay.
- The first load after the site has been idle can take 30–60 seconds (free hosting).
- The confidence cutoff is CONFIDENCE_THRESHOLD in backend/app/main.py.
- On WSL, if localhost:8443 does not load from Windows, use the IP from hostname -I.
