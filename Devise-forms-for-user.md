For customising the devise forms for user authentication(sign_in, sign_up and passwords) follow these steps:

# Generate Devise controllers for user scope:
`rails g devise:controllers users`

And then in the routes replace `devise_for :users` with following:

`devise_for :users, controllers: {`
    `sessions: 'users/sessions',`
    `registrations: 'users/registrations',`
    `passwords: 'users/passwords'`
`}`

# Generate Devise views for users scope:
`rails g devise:views users`

You can find the devise controllers in:
`app/controllers/users`

and devise views in:
`app/views/users`

Once you follow all the above details start customising the devise authentication pages according to your choice.

