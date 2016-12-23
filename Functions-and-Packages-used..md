The integral part of the code is selecting the chunk of the comments, with a query to select an area to work upon for example a specific subreddit or the comments where the upvotes are greater than 1000 etc.the function for this is:
`dataframe<- function(upvotes){
           
           db <- src_sqlite('database.sqlite', create = F)
           db_subset <- db %>%
             tbl('May2015')
            
            db_subset <- db %>% 
                tbl('May2015') %>% 
                filter(ups > upvotes)
            df <- data.frame(db_subset)  
            return(df)
                 }`
here using which we can select a specific number of comments based upon their upvotes, and do rest of the analysis.The code used is of course that for taking out the comments in a specific subreddit:

`dataframe<- function(subreddit){
           
           sub<- subreddit
           db <- src_sqlite('../input/database.sqlite', create = F)
           db_subset <- db %>%
              tbl('May2015')
           
              db_subset <- db %>% 
                tbl('May2015') %>% 
                filter(subreddit == sub)
            df <- data.frame(db_subset)  
            return(df)
                 }`

This code utilizes the tidytext package of R, and works using the tidy data principles.Tidy datasets are easy to manipulate, model and visualize, and have a specific structure: each variable is a column, each observation is a row, and each type of observational unit is a table. This framework makes it easy to tidy messy datasets because only a small set of tools are needed to deal with a wide range of untidy datasets. This structure also makes it easier to develop tidy tools for data analysis, tools that both input and output tidy datasets.
In the tidytext package, there is a function unnest_tokens which has this functionality; it restructures text into a one-token-per-row format. This function is a way to convert a data frame with a text column to be one-token-per-row.

`tidy_df1<-unnest_tokens(df1,word,body)`
 
This function uses the [tokenizers](https://github.com/lmullen/tokenizers) package to separate each line into words.
This helps us in our further analysis, using only words namely calculating the net sentiment of a sentence or comparing two subreddits for their use of words.
