||=========================||  
||                         ||  
||   VENNOTE /SRV FOLDER   ||  
||                         ||  
||=========================||  

This is the shared location of repositories for both development of backend and frontend, and showcase of the production branch

/srv contains the following files:


/backend
    -This is specifically for testing backend features. The frontend repository will be a proven branch, updated only with new
        features when they are relatively bug-free
    -The backend branch will be bleeding edge
    -It is the responibility of the backend team to communicate with the frontend team about the appropiate branch to use and
        to make sure that the frontend branch used is updated. Cron jobs will be created upon request
    -It is the responsibility of the frontend team to provide a release_notes.txt with the branch detailing the limitations
        of the current branch

    This vennote repository will be served on ports XXXX using sockets XXXX and XXXXX


/frontend
    -This is specifically for testing frontend features. The backend repository will be a proven branch, updated only with new
        features when they are relatively bug-free
    -The frontend branch will be bleeding edge
    -It is the responsibility of the frontend team to communicate with the backend team about the appropiate branch to use and
        to make sure that the backend branch used is updated. Cron jobs will be created upon request
    -It is the responsibility of the backend team to provide a release_notes.txt with the branch detailing the limitations
        of the current branch

     This vennote repository will be served on ports XXXX using sockets XXXX and XXXX


/production
    This will be the combination of both frontend and backend stable branches for the purpose of presenting our project to others
    This repositiry will be kept up to date via nightly (like 7am) git pulls via cron

    This vennote reposity will be served on ports 80, 443 using sockets XXXX and XXXX
