## Webapp Progress
I’ve put all the elements I think I need in the `.html` file. Now I am trying to code them up to be functional. The first milestone will be to simply upload a `.WAV` and convert it into an `.a18` file.

Upon second thought, I should just make that function its own GitHub pages web app as I use it a decent amount, and using the terminal every time can be a bit cumbersome. I also forget how I’ve set it up if I haven’t used it in a while.

There is something called *Web Assembly* that seems to compile Rust code (and C family code) into a JS-callable script. This is how I hope to integrate the a1800 codec into the webapp. I’m hoping this will be the quickest solution.

I hope to create this app so parents have an easy time of getting on the internet, uploading their desired audio, and editing right in the browser. No downloads required. I also want to have this all work client-side so I don’t have to run a vulnerable server, and so the user’s information is protected as it will never leave their computer, so no chance of personal data being stolen or viewed without the user’s consent.

## Function Planning
Another instance of lack of planning: I’ve really slowed down when it comes to wiring up the functionality due to lack of knowledge. I need to plan my intentions so I can focus on implementation instead of wondering what to do.

---
<table align="center">
<thead>
<tr>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/24-October-2026">⟵ Older</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/Working-Developer-Log">Table of Contents</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/26-October-2026">Newer ⟶</a></th>
</tr>
</thead>