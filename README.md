# Comic Lookup

A lightweight Netlify app for comic lookups, with optional save and photo-upload features.

## Deployment Setup

1. Create a new GitHub repository and upload this project.
2. Create a Netlify site and connect it to the GitHub repository.
3. In Netlify, add the required environment variables.
4. Update the Airtable base ID placeholder in `index.html`.
5. Deploy.

## Environment Variables

### Required

- `ANTHROPIC_API_KEY`: Your Anthropic API key.

### Optional (Only for save + photo features)

- `AIRTABLE_TOKEN`
- `CLOUDINARY_CLOUD_NAME`
- `CLOUDINARY_API_KEY`
- `CLOUDINARY_API_SECRET`

## Project Notes

- Replace `REPLACE_WITH_BASE_ID` in `index.html` with your Airtable base ID.
- If you do not need save/photo functionality, you can skip the optional variables.
