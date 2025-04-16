
## Create a New Supabase Edge Function.
Create a new function called `reverseString`:
```
supabase functions new reverseString
 ```
This will create a new file at: `supabase/functions/reverseString/index.ts`


## Run the Function Locally
Start the local development server for your Edge Function:
```
supabase functions serve reverseString
 ```

## Test the Function via `curl`.
Send a POST request to the local function using `curl`
```
  curl -i --location --request POST 'http://127.0.0.1:54321/functions/v1/reverseString' \
    --header 'Authorization: Bearer <your-anon-key' \
    --header 'Content-Type: application/json' \
    --data '{"text":"HELLO"}'
```
Replace `<your-anon-key>` with your actual Supabase anon key.

Expected output:

![image](https://github.com/user-attachments/assets/710d2fb0-84e1-4247-99c5-58901f1e7e30)

  
## Add a Unit Test for the Edge Function
- Create a test file at:
```
supabase/tests/functions/reverseString.test.ts
```
## Run the Test
```
deno test --allow-net supabase/tests/functions/reverseString.test.ts
```

Test Output:

![image](https://github.com/user-attachments/assets/e8367ce1-9612-4486-9cf5-71fc2ab55eaa)
