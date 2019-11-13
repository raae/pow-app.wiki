


added the prop
`variant="contained"`

![1_year_of_POW-variant= contained -25](https://user-images.githubusercontent.com/7642493/68376212-8478be00-0148-11ea-921e-9d5c46678053.jpg)

git push origin angels-page-#36

success and cancel
`http://localhost:8000/success/`
`http://localhost:8000/cancel/`

`//   console.log(window.Stripe)`

I ❤️ arrays, but do arrays love me back?

![1_year_of_POW-map-41 2](https://user-images.githubusercontent.com/7642493/68749617-d44efd80-05fe-11ea-88ac-7668e96d2295.jpg)


![1_year_of_POW-TypeError-props description_is_undefined_map-42](https://user-images.githubusercontent.com/7642493/68749631-da44de80-05fe-11ea-975b-63feb1f64081.jpg)

Then I gave every `<AngelCard />` instance a description prop with an array. And then it worked 😺

for example:
`description={[`
              `"Lifetime access to POW! for one person.",`
              `"VIP Treatment at the launch party for you and your +1 guest.",`
              `"A 30-minute talk on privacy in apps to be delivered after March 8th anywhere in Scandinavia or as a video conference.",`
            `]}`

![1_year_of_POW-map-43](https://user-images.githubusercontent.com/7642493/68749734-03656f00-05ff-11ea-8b12-31e1a73ff959.jpg)




You do not need skuProp on AngelCard, they are not used.

![1_year_of_POW-skuProp-44](https://user-images.githubusercontent.com/7642493/68751025-2b55d200-0601-11ea-97b3-10778b79839e.jpg)



Material buttons do not except `buttonTextPropProp` as a `prop`. So I removed it as it is no good to have unused code. 😺

Its also good to never name a `prop`, something with "prop". 💀


![1_year_of_POW-Material_buttons_do_not_except_buttonTextPropProp-45](https://user-images.githubusercontent.com/7642493/68751395-cbabf680-0601-11ea-8594-c858f84bdd82.jpg)

`{" "}` adds a space character (👽) and is not needed. 
`{" "}`

