While the existing Tuxedo [bankapp](http://docs.oracle.com/cd/E53645_01/tuxedo/docs12cr2/tutor/tutba.html) sample application demonstrates a number of Tuxedo features including:

1. Global (XA) transactions
2. Variety of buffer types (FML or FML32, VIEW or VIEW32)
3. MP configuration
4. Request/response and conversational services
5. Tuxedo events
6. Security services - authentication

However it does have some drawbacks and doesn't demonstrate much in the way of newer Tuxedo features such as:

1. Uses the embedded SQL database /D instead of a real database.
2. Everything is written in C, so no C++, COBOL, Java, Python, Ruby, or PHP services
3. No use of SCA
4. No use of multi-threading or application created context
5. No use of application packaging
6. No use of SOAP or REST based services
7. No use of domains
8. more...

