Base health is the health reset to, on launch of the mod ( using the library)
it is used like this
\
`
        void Start() \
        { \
           setBaseHealth(150); \
        } \
`
\
setBaseHealth needs to be in Start(), OnJoin() and OnLeave().
setHealth is a better alternative.