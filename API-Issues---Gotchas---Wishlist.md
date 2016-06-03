Things with the API that you wish you knew sooner:
* check for 'message' prior to using results from the api

        if 'message' in symmetrix_list_response:
        # Unisphere returns a key called 'message' in a dict when no results found
        # you can get the value of 'message' and print it to see what the issue is
        message = symmetrix_list_response.get('message')

* another thing
* and another
