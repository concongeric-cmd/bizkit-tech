# Notes

- **Explain one fix.** The same day rental and undercharged rentals are caused by date subtracting. So June 10 - June 10 is equal to 0. Fixed it by adding a plus 1.
- **Show the failure.** 

Given: 
start_a = June 10
end_a   = June 15

start_b = June 12
end_b   = June 13

start_b <= start_a <= end_b  = June 12 <= June 10 <= June 13 = false 
but with start_a <= end_b and start_b <= end_a = June 10 <= June 13 = true, June 12 <= June 15 = true

- **AI use (this won't count against you).** I use github copilot for primary code checking and generation. I instruct it to identify problems to confirm my initial analysis. Then I elaborate the situation through either Claude or ChatGPT. I primarily do the checking by myself by checking the generated code data flow and syntax and check its output via functionality test.