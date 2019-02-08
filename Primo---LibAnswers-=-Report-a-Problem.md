First you will need to add some code to your Primo javascript file from the customization manager (custom.js in our case). 

[report_a_problem.js](https://library.northeastern.edu/sites/default/files/public/report_a_problem.js)

You will need to tweak the URL in a couple of places, but it should work otherwise. I didn't write this code, so don't blame me or thank me for it!

On the Libanswers side, just go to LibAnswers->Admin->System Settings->Look & Feel->Custom JS/CSS Code and paste this code there:

[libanswers.js](https://library.northeastern.edu/sites/default/files/public/libanswers.js)

As noted in the code, you'll want to update "val4_0" to match the data field you want to auto-fill.