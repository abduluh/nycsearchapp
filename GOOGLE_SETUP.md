# Google Custom Search API - Complete Fix Guide

## The Problem
You're getting this error:
```json
{
  "error": {
    "code": 403,
    "message": "This project does not have the access to Custom Search JSON API."
  }
}
```

## The Solution - Step by Step

### Step 1: Go to Google Cloud Console
1. Open: https://console.cloud.google.com/
2. Make sure you're signed in
3. Select project: `nycproject-492322` (from the dropdown at the top)

### Step 2: Enable Custom Search JSON API
1. In the left sidebar, click **"APIs & Services"** → **"Library"**
2. In the search box, type: `Custom Search JSON API`
3. Click on **"Custom Search JSON API"** from the results
4. Click the **"Enable"** button
5. Wait for it to enable (should take a few seconds)

### Step 3: Verify API is Enabled
1. Go back to **"APIs & Services"** → **"Library"**
2. Search for `Custom Search JSON API` again
3. You should see it listed with **"API Enabled"** status

### Step 4: Check API Key (Optional but Recommended)
1. Go to **"APIs & Services"** → **"Credentials"**
2. Find your API key: `AIzaSyCPNQW8OTSW2lAznO8UZY484k0aAY10pLI`
3. Click on it
4. Under **"API restrictions"**, make sure either:
   - **"Don't restrict key"** is selected, OR
   - **"Custom Search JSON API"** is in the allowed APIs list

### Step 5: Test the API
Open a terminal and run:
```bash
curl "https://www.googleapis.com/customsearch/v1?key=AIzaSyCPNQW8OTSW2lAznO8UZY484k0aAY10pLI&cx=a09920e83d8a94a9a&q=nyc+apartments&num=1"
```

**Expected result:** JSON with search results, not an error.

## If Still Not Working

### Check Billing
Some Google APIs require billing to be enabled:
1. Go to https://console.cloud.google.com/billing
2. Make sure billing is enabled for `nycproject-492322`

### Verify Search Engine
1. Go to https://programmablesearchengine.google.com/
2. Make sure your search engine is **"Active"** (not paused)
3. Check the Search Engine ID matches: `a09920e83d8a94a9a`

## Quick Test Commands

After enabling the API, test with these commands:

```bash
# Test 1: Basic API access
curl "https://www.googleapis.com/customsearch/v1?key=AIzaSyCPNQW8OTSW2lAznO8UZY484k0aAY10pLI&cx=a09920e83d8a94a9a&q=test"

# Test 2: Rental search
curl "https://www.googleapis.com/customsearch/v1?key=AIzaSyCPNQW8OTSW2lAznO8UZY484k0aAY10pLI&cx=a09920e83d8a94a9a&q=nyc+apartments+for+rent&num=3"
```

## Success Indicators
- ✅ No 403 error
- ✅ JSON response with `items` array
- ✅ Each item has `title`, `link`, `snippet` fields

Once this works, your rental search app will fetch live data from Google!
- ✅ Go to: https://console.cloud.google.com/apis/library/customsearch.googleapis.com?project=nycproject-492322
- ✅ Click "Enable"

### 2. Check API Key Restrictions
- Go to: https://console.cloud.google.com/apis/credentials?project=nycproject-492322
- Find API key: `AIzaSyCPNQW8OTSW2lAznO8UZY484k0aAY10pLI`
- Click on it → "API restrictions" tab
- If "Restrict key" is checked, either:
  - Remove all restrictions, OR
  - Add "Custom Search JSON API" to allowed APIs

### 3. Enable Billing
- Go to: https://console.cloud.google.com/billing?project=nycproject-492322
- If no billing account linked, create one
- Custom Search API has free quota, but billing account may still be required

### 4. Verify Search Engine
- Go to: https://programmablesearchengine.google.com/controlpanel/all
- Make sure your search engine is "Active" (not paused)
- Check that it's configured to search websites (not just your own site)

### 5. Test Again
```bash
curl "https://www.googleapis.com/customsearch/v1?key=AIzaSyCPNQW8OTSW2lAznO8UZY484k0aAY10pLI&cx=a09920e83d8a94a9a&q=nyc+apartments&num=1"
```

**Expected result:** JSON with `items` array containing search results