# GOTO destinations & end of script
If a number appears at the start of the line rather than inside one, for instance:
>84

It becomes a GOTO destination. These GOTO destinations are completely constant, meaning their values do not change when assigning numbers values nor do they support pointers in any way either.


GOTOs are the only way of redirecting control flow. 
The Keyword GOTO uses the following syntax:
>GOTO{Variable}

When control reaches a GOTO statement, control redirects to the GOTO destination equal to the value of {Variable}.

So in the code snippet:


>(code block a)
>69
>3
>(code block b)
>2
>69
>(code block c)
>1
>GOTO{variable}

If variable is equal to 1,