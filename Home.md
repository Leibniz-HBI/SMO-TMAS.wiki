# Using Interactive Shiny Apps for Twitter Data Analysis: An introductory Tutorial
Author: Jason Young
Date: 15.10.2019

# Abstract
This tutorial describes the theory, development and practical use of Shiny web applications [apps] to enhance social science research. It builds on the practical case of developing a Shiny app for Twitter Data Analysis. With a hands on approach the tutorial guides through the programming basics and the development of the app. Lastly, future additions and improvements as well as the potential of apps for social science research are discussed.

# I. Introduction

The goal of this tutorial is to explore the capabilities of interactive Shiny apps for social science research by providing an understanding of the functionalities and operating principles of Shiny apps. This will be demonstrated based on a practical case by developing a basic Shiny app to harvest and visualize Twitter data.

In particular, the tutorial will provide a hands-on introduction with codes and practical tutorials to answer the following two questions:

1) What are the functionalities and operating principles of Shiny apps?
2) How can Shiny apps be used to harvest and visualize Twitter data?

To start off, the tutorial will give some background on Shiny apps and its application possibilities. The main part of the tutorial will then focus on practical application and explain how to build a basic Shiny app in Chapter III. and how to apply it to a specific case in Chapter IV. Section V then concludes with a discussion of the possibilities and challenges of using interactive Shiny Applications in social science research.

# II. Background

## What is Shiny

Shiny is a complementary package of R [see @r_core_team_r:_2019] that allows to build web apps as delivery vehicles for R-scripts. It was developped by Winston Chang, Joe Cheng, J. J Allaire, Yihui Xie and Jonathan McPherson [@chang_shiny:_2019] and is available for free on github and the Comprehensive R Archive Network [CRAN], the official packages repository for R. In particular, Shiny allows to build apps straight from R without using any other web programming languages. In other words, no HTML/CSS/JavaScript or other web development knoweldge is required to develop a Shiny app. These apps can be maintained by a local computer or by a web server running R. Hosting apps on a web server is particularly useful, as users can interact with analyses through a browser without needing to program. Finally, there is a vibrant community of Shiny app developers — many of whom share the code they used to create their apps on sites such as this one.

## How can Shiny be used
Shiny is a basic but very flexible way of making data available and it can be used in a variaty of settings. An overview of Shiny apps can be found in the official [*Shiny Showcase*](https://shiny.rstudio.com/gallery/) on the shiny web site [see @r_shiny_rshiny_2017]. Many of these are simple tools for interactive data visualization, yet Shiny enables development of apps for just about anything. 

Shiny apps have been used sucessfully to facilitate learning and teaching [see @fawcett_using_2018; @kemel_how_2019]. Shiny is also a valuable research tool to share data within groups of scientists or to allow interactive sharing of results which allows innovative, straightforward and customized insights. With the easy implementation of interactive visualizations and dashboards (see dashboards section below), Shiny is also a potent business tool that allows innovative data monitoring and analyzsis in the private industry.

Beyond statistical concepts like data visualization and analysis, shiny apps are also a great way to teach R skills themselves. The learnr package facilitates the learning process explicitly by making the construction of custom R tutorials easier than ever. Each learnr tutorial is a shiny interactive document. 

# III. How to build a basic Shiny app

There are many useful teaching aids and tutorials available for free to learn how to build Shiny apps such as [*Shiny Fundamentals with R*](https://www.datacamp.com/tracks/shiny-fundamentals-with-r) provided by DataCamp [see -@datacamp_shiny_2019], [*Learn Shiny*](https://shiny.rstudio.com) available on the official Shiny web site [see @r_shiny_r_2017] or [*Building Shiny Apps*](http://deanattali.com/blog/building-shiny-apps-tutorial/) a by Dean Attali [see -@attali_building_2017]. R Studio also provides a handy [*cheatsheet*](https://rstudio.com/resources/cheatsheets/) on the RStudio web site [see @r_studio_r_201] to remember all the specific coding details. In addition, the Shiny package also has eleven built-in, self-contained Shiny apps as examples to demonstrate how Shiny works. The examples can be accessed with the following code:

```{r eval=FALSE, include=TRUE}
library(shiny)
runExample()
#Shows the name of the 11 examples
runExample("02_text")
#Selecting desired valid example
```

## Structure of a Shiny app
Eventhough elaborarted Shiny apps can get complex, each Shiny app fundamentally consists of the following three main components:

1) User Interface [UI] component: Consisting of specific input and output functions written in R generating html code for the layout of the app
2) Server Instruction component: Contains instructions on how to assemble inptus into outputs in order to build an app.
3) shinyApp component: Knits the UI and server instructions together using to create Shiny app objects.

Template that will launch an empty app that serves as foundation for every Shiny app:
```{r eval=FALSE, include=TRUE}
library(shiny)
ui <- fluidPage() 
#1) UI component consisting of *Input() functions and *Output() functions 
#written R generating html code
server <- function(input, output) {}
#2) Server instructions component
shinyApp(ui = ui, server = server)
#3) shinyApp component
```

## The UI component

### Customizing the Layout of the UI Component
Shiny uses the function fluidPage to create a display that automatically adjusts to the dimensions of a user’s browser window. The UI of an app can be costumized by placing the following elements in the fluidPage function [see @r_shiny_r_2017]:

* Title: titlePanel()
* Sidebar: sidebarLayout(sidebarPanel(),mainPanel("main panel"))
* Multi-page layout including a navigation bar: navbarPage()
* Grid system layout: fluidRow(column ())

More advanced layout options are shown in the [*Shiny Application Layout Guide*](https://shiny.rstudio.com/articles/layout-guide.html) available on the official Shiny web site [see @r_shiny_r_2017]. 

After choosing a basic layout option, further content can be added to a Shiny app by placing Shiny’s HTML tag functions inside the above listed Panel functions. These HTML tag functions parallel common HTML5 tags. The full Shiny HTML tags glossary can be found in the shiny::tags object, which contains 110 HTML tags:
```{r eval=FALSE, include=TRUE}
shiny::tags
#Shows all 110 HTML tags available to customize the UI
```

These HTML tags are added as arguments to the fluidPage() section in the UI component as shown in the following code block, which creates a customized multi-page layout app:
```{r eval=FALSE, include=TRUE)}
ui <- fluidPage(
navbarPage('',
  tabPanel('Home', strong('Using Interactive Shiny Apps for Social Science Research: 
                          Methodological Considerations and Practical Applications'), p(''),
           p(em('Tutorial written by Jason Young')), 
           p('This app was developed by Jason Young to show the UI layout options of Shiny.',
             style='font-family:arial; font-si16pt; color:red'), p('The first tab', span('HTML tags',
             style ='color:blue'), 'shows useful Shiny HTML tags'), p('The second tab', 
             span('Links', style='color:blue'), 'inlcudes helpful links to build Shiny apps')),
  tabPanel('HTML tags', h1('List of useful Shiny HTML tags'), tags$ul(tags$li('A paragraph of text:', span('p', style='color:red')), 
     tags$li('A first level header:',  span('h1', style='color:red')),
     tags$li('A hyper link:', span('a', style='color:red')),
     tags$li('A line break:',  span('br', style='color:red')),
     tags$li('A division of text with a uniform style:', span('div', style='color:red')), 
     tags$li('Italicized text:',  span('em', style='color:red')),
     tags$li('An in-line division of text with a uniform style:',  span('span', style='color:red')),
     tags$li('Bold text:',  span('strong', style='color:red')),
     tags$li('A formatted block of code:',  span('code', style='color:red')))),
  tabPanel('Links', h1('List of useful Shiny HTML tags'), a('www.shiny.rstudio.com'), br(), a('www.rstudio.com/resources/cheatsheets/'), br(), a('www.datacamp.com/tracks/shiny-fundamentals-with-r'), br(), a('www.deanattali.com/blog/building-shiny-apps-tutorial/'))))
server <- function(input, output) {}
shinyApp(ui = ui, server = server)
```
### Adding Inputs to the UI Component
Inputs are reactive objects (so called widgets) that the user of the app can toggle such as buttons, checkboxes, sliders, drop down menus or inputs such as text, files, numbers, dates or passwords.

Similar to the HTML tags the input functions are added as arguments to the fluidPage() section and take the following basic syntax:
```{r eval=FALSE, include=TRUE}
ui <- fluidPage(sliderInput(
#Specifiying the input function (a slider in this case)
        inputId = 'num',
#Id to access the input function
#For internal purposes only - not shown in the app
#inputId = can also be omitted
        label = 'Choose a number',
#Label to explain the input function to the user 
#For external purposes - displayed near the input object
#Use empty character case (' ') to exclude label
        value = 25, min = 1, max = 100))
#Further input function specific arguments
#Specific arguments can be found by looking at the help page of the function (e.g. ?sliderInput)
```

The most useful widgets to build Shiny apps are shown in the following code block, which recreates the customized app from above:
```{r eval=FALSE, include=TRUE}
ui <- fluidPage(
navbarPage('',
  tabPanel('Home', strong('Using Interactive Shiny Apps for Social Science Research: 
                          Methodological Considerations and Practical Applications'), p(''),
           p(em('Tutorial written by Jason Young')), 
           p('This app was developed by Jason Young to show the UI layout options of Shiny.',
             style='font-family:arial; font-si16pt; color:red'), p('The first tab', span('HTML tags',
             style ='color:blue'), 'shows useful Shiny HTML tags'), p('The second tab', 
             span('Links', style='color:blue'), 'inlcudes helpful links to build Shiny apps'), p('The thrid tab', 
             span('Widgets', style='color:blue'), 'shows useful widgets to build Shiny apps')),
  tabPanel('HTML tags', h1('List of useful Shiny HTML tags'), tags$ul(tags$li('A paragraph of text:', span('p', style='color:red')), 
     tags$li('A first level header:',  span('h1', style='color:red')),
     tags$li('A hyper link:', span('a', style='color:red')),
     tags$li('A line break:',  span('br', style='color:red')),
     tags$li('A division of text with a uniform style:', span('div', style='color:red')), 
     tags$li('Italicized text:',  span('em', style='color:red')),
     tags$li('An in-line division of text with a uniform style:',  span('span', style='color:red')),
     tags$li('Bold text:',  span('strong', style='color:red')),
     tags$li('A formatted block of code:',  span('code', style='color:red')))),
  tabPanel('Links', h1('List of useful Shiny HTML tags'), a('www.shiny.rstudio.com'), br(), a('www.rstudio.com/resources/cheatsheets/'), br(), a('www.datacamp.com/tracks/shiny-fundamentals-with-r'), br(), a('www.deanattali.com/blog/building-shiny-apps-tutorial/')),
    tabPanel('Widgets', h1('Basic widgets'),
          h3("Buttons"),actionButton("action", "Action"),br(),br(),submitButton("Submit"),
          h3("Single checkbox"),checkboxInput("checkbox", "Choice A", value = TRUE),
          checkboxGroupInput("checkGroup", h3("Checkbox group"),choices = list("Choice 1" = 1, 
            "Choice 2" = 2,"Choice 3" = 3), selected = 1),
          dateInput("date", h3("Date input"), value = "2019-10-08"),
          dateRangeInput("dates", h3("Date range")),
          fileInput("file", h3("File input")),
          h3("Help text"),helpText("Note: help text isn't a true widget,", 
            "but it provides an easy way to add text to", "accompany other widgets."),   
          numericInput("num", h3("Numeric input"), value = 1),
          radioButtons("radio", h3("Radio buttons"), choices = list("Choice 1" = 1, "Choice 2" = 2,
            "Choice 3" = 3),selected = 1),
          selectInput("select", h3("Select box"), choices = list("Choice 1" = 1, "Choice 2" = 2,
            "Choice 3" = 3), selected = 1),
          sliderInput("slider1", h3("Sliders"), min = 0, max = 100, value = 50),
          sliderInput("slider2", "", min = 0, max = 100, value = c(25, 75)),
          textInput("text", h3("Text input"), value = "Enter text..."))))
server <- function(input, output) {}
shinyApp(ui = ui, server = server)
```

### Adding Outputs to the UI Component
Outputs are reactive objects that the user see as a result of their inputs such as:

* Tables: tableOutput(), dataTableOutput()
* raw HTML: htmlOutput()
* Images: imageOutput()
* Plots: plotOutput()
* Text: textOutput(), verbatimTextOutput()
* Shiny UI elements: uiOutput()

The output functions are also added as arguments to the fluidPage() section and take the following basic syntax:
```{r eval=FALSE, include=TRUE}
ui <- fluidPage(plotOutput(
#Specifiying the output function (a plot in this case)
outputId = 'hist',
#Id to identify the output function
#For internal purposes only - not shown in the app
#outputId = can also be omitted
...))
#Further output function specific arguments
#Specific arguments can be found by looking at the help page of the function (e.g. ?plotOutput)
```
Placing an output function in the UI component tells Shiny where to display an object. But the instructions of how to build the object are still missing
These instructions have to be provided in the server component as shown below.

## The Server Component
The server function contains instructions on how to assemble inptus into outputs. It plays a special role in the Shiny process as it builds a list-like object that contains all of the code needed to update the R objects in an app. Each R object needs to have its own entry in the list [see @r_shiny_r_2017].

There are three basic rules to write the server function:

1) Save output objects to output: Output objects have to be saved to output$
2) Build the output with render(): Output objects have to be built with a render function
3) Save input objects to input: Access input values with input$

These rules are explained separately and in more detail in the following three sub-sections.

1) Saving output objects to output$
To incude outputs in a Shiny app, the output objects specified in the UI component have to be saved in the server function as output$outputId:
```{r eval=FALSE, include=TRUE}
server <- function(input, output) {
output$hist <- ... }
#using the outputId specified in the UI component
```

2) Building objects to display with render 

The render function assembles output objects into HTML for their final appearance and keeps track of their reactions and reactivity. In other words, the server function creates reactivity by using inputs to build rendered outputs [see @r_shiny_r_2017]. T

The following render() functions are available:

* Tables (data frame, matrix, other table like structures): renderTable(), renderDataTable()
* Raw html: htmlOutput()
* Images (saved as a link to a source file): renderImage()
* Plots: renderPlot()
* Text: renderText()
* Shiny UI elements such as Shiny tag objects or HTML: renderUI()
* Code blocks of printed output: renderPrint()

Each output entry in the UI component should contain the output of one of the above render functions and each render function takes a single argument: an R expression surrounded by braces {} as shown the following code chunk. The expression will be re-run every time a user changes the value of a widget in order to update the output object [see @r_shiny_r_2017].
```{r eval=FALSE, include=TRUE}
server <- function(input, output) {
output$hist <- renderPlot({  })
}
#specify type of object to build
#rendering hist as a plot in this case
#hist has to be specified as output in the UI component
```

3) Saving input objects to input$:
To create an interactive Shiny app, the values of input objects have to be connected to output objects. The current values of input objects are saved under the inputId specified in the UI component. To customize outputs based in these current input values, the have to be saved in the server function as input$inputId. Shiny will then automatically make an object reactive if the object uses an input value. Shiny tracks which outputs depend on which widgets. When a user changes a widget, Shiny will rebuild all of the outputs that depend on the widget, using the new value of the widget as it goes. As a result, the rebuilt objects will be completely up-to-date.

For example, the code junk below creates a basic Shiny app with a reactive histogram output by calling the value of a slider input function called num:
```{r eval=FALSE, include=TRUE}
library(shiny)
ui <- fluidPage(
titlePanel('Using Interactive Shiny Apps for Social Science Research: 
                          Methodological Considerations and Practical Applications'),
sidebarLayout( 
  sidebarPanel(
    p(em('Tutorial written by Jason Young')), 
           p('This app was developed by Jason Young to show how the server function assembles inptus into outputs.',
             style='font-family:arial; font-si16pt; color:red'), p('The', span('slider input',
             style ='color:blue'), 'in the main panel on the right can be', span('adjusted',
             style ='color:blue'), 'to customize the histogramm')
    ),
  mainPanel(
    sliderInput(inputId = 'num', label = 'Choose a number',
                            value = 25, min = 1, max = 100), 
plotOutput(outputId = 'hist')
)))
#1) UI component for a slider input and histogram output
server <- function(input, output) {
output$hist <- renderPlot({
hist(rnorm(input$num))
#using the Id specified in the input function as input for the histogram 
#rnorm = n random normal values, where n is a number set by the user with the slider
  })}
#2) Server instructions for a slider input and histogram output
shinyApp(ui = ui, server = server)
#3) shinyApp
```

## How to share a Shiny app
Every Shiny app is maintained by a computer running R. In the template example above, the Shiny app runs on a local computer using the currently open R-session. However, as Shiny apps are embedded in a web page, the local computer can easily be replaced with a server. This can either be a local server or a web server and the app can be shared either as R script or as a web page.

No matter how one arranges to share a Shiny app, it has to be saved in a standardized format: The app has to be contained in a single app.R script, which lives in one directory with every file the app needs [see @r_shiny_r_2017].

### Sharing Shiny apps as R scripts
App.R scripts can be shared as files by dicectly sendig them to specific users or by hosting them online. Shiny has three built in commands that make it easy to launch App.R scripts in R that are hosted online [see @r_shiny_r_2017]: 

* runUrl: Will download and launch a Shiny app in R straight from a weblink. To use runUrl, a Shiny app’s directory has to be saved as a zip file which is hosted at its own link on a web page. Anyone with access to the link can launch the app from inside R by running the following code:
```{r eval=FALSE, include=TRUE}
runUrl( "<specific weblink>")
```
* runGitHub: Will download and launch a Shiny app in R straight from [*GitHub*](www.github.com). GitHub is a popular free project hosting site for developers that provides many features to support collaboration, such as issue trackers, wikis, and close integration with the git version control system [see @{github_github_2017]. To share an app through GitHub, an app.R file has to be stored in a GitHub project repository, along with any supplementary files. Users can launch the app by running:
```{r eval=FALSE, include=TRUE}
runGitHub( "<specific repository name>", "<specific user name>")
```
* runGist: Will download and launch a Shiny app in R straight from [*GitHub Gist*](https://gist.github.com). Gist is by Github that allows to share files online, in anonymous way [see @github_gist_github_2017]. To  share an app via Gist the app.R file has to be uploaded to the gist web page which will then provide an anonymous URL to share the app, wich can be launch with the following code:
```{r eval=FALSE, include=TRUE}
runGist("<specific gist number>") where "<specific gist number>" is the number that appears at the end of your Gist’s web address.
```

### Sharing Shiny apps as web pages
Shiny apps can also be shored as web pages by hosting them at an own URL. This is one of the greatest advantages of using Shiny and definitely the most user friendly way of sharing apps. Uers can simply interact with the app through a web browser without having to use R at all. R Studio offers two easy ways to host Shiny apps as web pages:

* [*Shiny Server*](https://github.com/rstudio/shiny-server/blob/master/README.md): Shiny Server is a server program that builds a web server designed to host Shiny apps. Shiny Server is a free, open source programm available from the R Studio GitHub repository. At the time that this tutorial was written, Shiny Server was only explicitly supported for Linux servers (Ubuntu 14.04 and CentOS/RHEL 6 (64 bit) or greater) [see @r_studio_shiny_2019].
* [*shinyapps.io*](www.shinyapps.io): Shiny apps can be uploaded straight from an R session to a server hosted by R Studio. This is the easiest way to turn a Shiny app into a web page while still giving developpers complete control over their apps. The free tier includes 5 Applications and 25 Active Hours. Paid subsciption plans for more apps and more active hours range from 9-299 Dollars a month [see @r_studio_shinyapps_2017].

For the purpose of this tutorial it was decided to open a free account at [*shinyapps.io*](www.shinyapps.io) to host a Shiny app. After registering a free account, rsconnect has to be installed and configured on the local R session with the following command lines:

```{r eval=FALSE, include=TRUE}
install.packages('rsconnect')
library(rsconnect)
rsconnect::setAccountInfo(name="<ACCOUNT>", token="<TOKEN>", secret="<SECRET>")
#Configuring rsconnect passing in the token and secret from the Profile -> Tokens page.
```

After the account is set-up and configured, apps can either be deployed from the IDE itself by clicking on the publish button in the top right corner of the interface or you can use the deployApp command from the rsconnect package.
```{r eval=FALSE, include=TRUE}
rsconnect::deployApp("~/Desktop/Twitter-Analysis/Twitter-Analysis") 
```

## Practical application: Developing a Shiny app to harvest and visualize Twitter data

After establishing the Shiny app basics, the remainder of this tutorial is dedicated to creating a Shiny app that makes it easy for non-technical users to scrape and analyze Twitter data. The app should be connected to Twitter's API and allow users to scrape tweets and perform basic analysis of these without any technical knowledge.

Developing any Shiny app or dynamic data visualization can be split into four steps [see @ellis_thinking_2015]:

1) Data preparation and processing
2) Data analysis and visualization
3) Development and testing
4) Deploying an application online

### 1) Data preparation and processing

There are three well-kown R-packages to scrape Twitter data:
*	twitteR: A package designed to connect to Twitter's REST API [see @gentry_package_2016]. 
*	streamR: A package designed to connect to Twitter's streaming API [see @barbera_access_2018].
*	RCurl package: A package designed to interaction with HTTP endpoints of web services [see @lang_package_2018]. 

For the purpose of this tutorial it was decided to harvest tweets with twitteR using the REST API. In order to embed twitteR into the app a Twitter developer account is needed and functions have to be programmed that automatically enable the Twitter authentication of the app and query the GET  statuses/user_timeline endpoint for specified twitter handles.

#### Setting-up a function to enable Twitter authentication 

As of March 2018 a [Twitter developer account](https://twitter.com/login?redirect_after_login=https%3A%2F%2Fdeveloper.twitter.com%2Fen%2Fapply%2Fuser) is needed to obtain Twitter data. Once the developer account is approved by Twitter, a new application has to be registered. An app is needed for Twitter to grant access to the data with a token based authentication method called Open Authentication [@twitter_public_policy_update_2017]. A respective app was registered with Twitter for the purpose of this tutorial and the following function was created to automatically enable the handshake between the app and Twitter using setup_twitter_oauth:
```{r eval=FALSE, include=TRUE}
if(!require('twitteR')) install.packages('twitteR')
library('twitteR')
# Installing package and loading library
authentication <- function(x){
  consumer_key = "PLACEHOLDERS"
  consumer_secret = "PLACEHOLDERS"
  access_token = "PLACEHOLDERS"
  access_secret = "PLACEHOLDERS"
  setup_twitter_oauth(consumer_key, consumer_secret, access_token, access_secret)
# Function to authenticate the app with the Open Authentication Credentials
}
```

#### Setting-up a function to harvest tweets of specific Twitter handles and arranging the results into a data frame 

Next, a function that queries the GET statuses/user_timeline endpoint and creates a data frame containing the results was created in order that user of the app can scrape tweets of specific twitter handles. The GET statuses/user_timeline endpoint accepts 180 requests per 15 minutes and returns up to 200 tweets per request. The data also includes metadata on the author of each tweet at the time the API request was made (not when the Tweet was created) [@twitter_twitter_2019]. 

```{r eval=FALSE, include=TRUE}
if(!require('dplyr')) install.packages('dplyr')
library('dplyr') #Data wrangling
if(!require('lubridate')) install.packages('lubridate')
library('lubridate') #Changing date format
pull_tweets <- function(twitter_handle, n){
      tweets <- userTimeline(user = twitter_handle,                                            # pull tweets
                             n = n, 
                             excludeReplies = TRUE) %>%                                        # source tweets
              twListToDF() %>%                                                                 # reformat into data frame
              dplyr::select(text, created, retweetCount, favoriteCount, statusSource, id) %>%  # select useful rows
              dplyr::mutate(ratio = retweetCount/favoriteCount,                                # ratio: retweet/favorite
                            new_tz = format(created, tz = "CET"),                              # new time zone
                            day_of_week = wday(new_tz, label = TRUE),                          # day of the week 
                            hour = hour(new_tz),                                               # hour 
                            month = month(new_tz))                                             # month
      return(tweets)
}
```

# Setting-up a function to harvest tweets of keywords / hashtags and arranging the results into a data frame 
```{r eval=FALSE, include=TRUE}
pull_topics <- function(twitter_topic, n){
  tweets <- searchTwitter(searchString = twitter_topic,                                            # pull tweets
                         n = n, retryOnRateLimit=120) %>%     
    twListToDF() %>%                                                                 # reformat into dataframe
    dplyr::select(screenName, text, created, retweetCount, favoriteCount, statusSource, id, longitude, latitude) %>%  # select useful rows
    dplyr::mutate(ratio = retweetCount/favoriteCount,                     # ratio: retweet/favorite
                  new_tz = format(created, tz = "CET"),                              # new time zone
                  day_of_week = wday(new_tz, label = TRUE),                          # day of the week 
                  hour = hour(new_tz),                                               # hour 
                  month = month(new_tz))                                             # month
  return(tweets)
}
```

The following code chunk tests whether the functions are set up correctly by scraping the last 180 tweets of the Twitter handle 'BredowInstitut' and the hashtag 'LeibnizWGL':
```{r eval=FALSE, include=TRUE}
authentication()
temp_tweets <- pull_tweets("BredowInstitut", 200)
View(temp_tweets)
temp_topics <- pull_topics("LeibnizWGL", 200)
View(temp_topics)
```

### 2) Data analysis and visualization

Before creating any Shiny application, it is useful to come up with suitable analysis and visualization tools in order to get the best representation of the data within the app afterwards. 

In order to come up with suitable data analysis and visualization tools the following existing apps with open-source code available on GitHub were reviewed:
* [*twittR*](https://github.com/evanm31/twittR): A Shiny app developed by Evan Moore (last revision in 2017), which creates a variety of informative figures based on the bag-of-words distribution of a corpus of Twitter data collected from either a user or a hashtag, including frequency barplots and wordclouds, a word correlation table and plot, topic modeling and a topic distribution heatmap and a random tweet generator.
* [*RShiny Dashboard for Twitter Analysis*](https://github.com/harpooooooon/RShiny-Dashboard-for-Twitter-Analysis/blob/master/github%20export%20app.Rmd): A Shiny app developed by Nipunjeet Gujral (last revision in 2018)
* [*Twitter Use Analysis*](https://github.com/harpooooooon/RShiny-Dashboard-for-Twitter-Analysis): A Shiny dashboard developed by Murali Mohana Krishna Dandu (last revision in 2018), which creates charts to visualize the tweeting habits of an specific Twitter handles and plots ti measure the user engagement generated by each tweet.
* [*Twitter Talks, Shiny Sparks!*](https://medium.com/analytics-vidhya/twitter-talks-shiny-sparks-3ee28f41dc2b): A Shiny app developed by Nipunjeet Gujral (last revision in 2018), which plots token frequencies, word-clouds, sentiment analyses, bi-gram directional networks and correlation networks for a number of tweets with specific hashtags downloaded between 15th Sep'2018 - 22nd Sep'2018.
* [*Twitter Analytics*](https://aj17.shinyapps.io/twitteranalytics/): A Shiny app developed by Azka Javaid (last revision in 2019), which creates word clouds, topic models, sentiment analyses, text and emoji anayses of user's live tweets along with mapped network analyses of user's followings/followers.

Building on these examples and the respective open-source code, the following methods of data analysis and visualization were chosen for the scraped tweets:
* A bar chart depicting the days tweets are created
* A line plot depicting the time at which a tweet was created
* A pie graph depicting the source from which the tweet was sent 
* A histogram depicting the distributions of the retweet count and favorited count metrics

#### Setting-up a function to create a bar chart depicting the days of the week that the tweets were created:
```{r eval=FALSE, include=TRUE}
if(!require('plotly')) install.packages('plotly')
library('plotly') #interactive plots
tweets_per_day <- function(temp_tweets){
  freq_table <- data.frame(table(temp_tweets$day_of_week)) # forming a dataframe of frequency per day
  plot <- plot_ly(x = freq_table$Var1,                     # plotting 
                  y = freq_table$Freq,
                  type = "bar") %>% 
    layout(title = "Tweets per Day of the Week")
  
  return(plot)
}
```

#### Setting-up a function to create a line plot depicting the time at which the tweets were created:
```{r eval=FALSE, include=TRUE}
tweets_per_hour <- function(temp_tweets){
  freq_table <- data.frame(table(temp_tweets$hour))               # forming data frame of frequency per hour
  plot <- plot_ly(x = freq_table$Var1,                            # plotting 
                  y = freq_table$Freq,
                  type = "scatter",
                  mode = "line+markers") %>% 
      layout(title = "Distribution of Tweets in a Day",
           xaxis = list(title = "Hour (CET Time)"),
           yaxis = list(title = "Frequency"))
  
  return(plot)
}
```

#### Setting-up a function to create a pie graph depicting the source from which the tweets were sent:
```{r eval=FALSE, include=TRUE}
tweet_source <- function(temp_tweets){
    temp <- str_extract(temp_tweets$statusSource, ">(.*)<")   # selecting all characters between "><"
    temp <- gsub('<', "", temp)                               # removing the "<"
    temp <- gsub('>', "", temp)                               # removing the ">"
    
    temp_df <- data.frame(table(temp))                        # tabling the frequency of sources
    colnames(temp_df) <- c("source", "freq")                  # changing column names accorindingly
     
    pie <- plot_ly(data = temp_df,                            # plotting
                   labels = ~source,
                   values = ~freq,
                   type = "pie",
                   textinfo = 'label+percent',
                   textposition = 'inside')
    return(pie)
}
```

#### Setting-up a function to create a histogram depicting the distributions of the retweet count and favorited count metrics
```{r eval=FALSE, include=TRUE}
distributions <- function(temp_tweets){
  plot <- plot_ly(data = temp_tweets,         # plotting both RT and Fav distribution
             alpha = 0.6) %>%
    add_histogram(x = ~retweetCount, name = "Retweet") %>%
    add_histogram(x = ~favoriteCount, name = "Favorited") %>%
    layout(barmode = "overlay",
           xaxis = list(title = " "),
           title = "Distributions of Retweet and Favorited Counts")
  
  return(plot)
}
```

The following code chunk tests whether the functions are set up correctly by analzing the tweets of Dr. Puschmann scraped above:
```{r eval=FALSE, include=TRUE}
tweets_per_day(temp_tweets)
tweets_per_hour(temp_tweets)
distributions(temp_tweets)
tweet_source(temp_tweets)
```