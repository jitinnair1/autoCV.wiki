Once you have forked the repo and modified and deployed your CV, the direct URL to the CV will be something like `<username>.github.io/<repo-name>/cv.pdf` but if you want to have a cleaner looking, easy to remember URL, here's what you can do: 

# Step 1: Register custom domain 

Register an easy to remember URL for your CV. Else if you already have a domain for your personal website, maybe you can use a subdomain for your CV (If your website is `your-name.com` you can use `cv.your-name.com` for your CV)

# Step 2: Add custom domain to your repo 

Create a CNAME entry for your repo under `Settings -> Pages -> Custom Domain`

<img width="1277" alt="image" src="https://user-images.githubusercontent.com/2485715/232500927-38bd1f76-0664-40ec-96b6-deca605bdb2e.png">

# Step 3: Modify the `index.html` file

Modify the `index.html` which is in the `build` branch of the `autoCV` repo. Modify the URL as shown here. Let's say you want the subdomain to be `cv.your-name.com` the URL here would become `https://cv.your-name.com/cv.pdf`

If you don't find `index.html` file under your `build` branch, just create a new file in the `build` branch of your repo by using [this file](https://github.com/jitinnair1/autoCV/blob/main/index.html) as a template


<img width="1236" alt="Screenshot 2023-04-17 at 7 12 49 PM" src="https://user-images.githubusercontent.com/2485715/232502626-9bd25bf4-b6cd-436e-82e0-17a7a5a951c8.png">

# Step 4: Publish Changes
Publish these changes and now you can go to `cv.your-name.com` and it will redirect to your `cv.pdf` file


