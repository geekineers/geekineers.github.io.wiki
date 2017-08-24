1. Login to your Github account. You have to be a member of the geekineers group to be able to contribute.

2. Clone the repo to your local machine.

3. Go to the project directory and run:

   ```shell
   bundle update
   ```

4. Create a new blog post:

   1. Create a new `.md` file in the `_posts` directory.  Follow the naming convention as described here: https://jekyllrb.com/docs/posts/#creating-post-files
   2. Create the YAML front matter for your post. You can learn more about the front matter here: https://jekyllrb.com/docs/frontmatter/ . You can also check the front matter on previous blog posts for reference.
   3. Write your content. Content is written in markdown. Know more about writing posts here: https://jekyllrb.com/docs/posts/ .

5. If you have assets to include in your posts:

   1. Create a directory with the same name as your `.md` file (without the `.md` extension) in the `assets` directory.

   2. Upload your assets in the directory you created.

   3. Use your assets in your blog post:

      ```html
      <img src="/assets/<directory you created>/sample_image.png">
      ```

6. Go back to the root of your project directory and preview your changes:

   ```shell
   bundle exec jekyll serve
   ```

7. Once you're done writing your post, commit your changes to the `master` branch then push your updates:

   ```shell
   git add .
   git commit -m "New blog post"
   git push origin master
   ```

8. After pushing, Github will automatically render your new post. You can now view your post at: https://geekineers.github.io/
