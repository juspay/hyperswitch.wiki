> Mehak Samaiya, Ajeet Kumar and Aman Maurya

If money is the object, payment is the force. Payment puts money to work. So, less the friction in the process of making payments, the easier it is to put money to work. 

<div align="center">
<img src='https://github.com/juspay/hyperswitch/assets/115226524/ef9eb657-7ca2-4518-9992-710a043b4d45' width="40%" />
</div>
<div align="center"><i>Payment is the force</i></div>

<br/><br/>

One would think that making payments online should have been solved for well beyond doubt in 2023 but one would need to think again. Here are a few checkout experiences that caused me to drop off.

I’m evaluating checkout experiences across popular websites on these four categories:
- Presentation of payment methods
- Handling of user inputs
- Copywriting on the checkout page
- Navigation on the payment sheet

Let’s jump right in!

## Presentation of payment methods
Perhaps the most under noticed phenomenon in fintech over the last decade is the commoditization of payments. A decade ago, it was super revolutionary to accept payments online with a few lines of code. That is not the case any more. Commoditization of payments has led to a sharp increase in the diversity of payment methods.  
How you present payment methods to your customers on the checkout screen matters a lot. Unfortunately, there is no one right way to do it. However, there are a few things to be mindful of:

### Order of payment methods:

The order in which you present your available payment methods can directly impact your conversion rates by 5-8%. This is usually a tradeoff between processing fees and conversion rate. The only question you will have to answer is whether it is worth promoting the more expensive payment method if it offers a better checkout experience (and a better conversion rate). Here’s an example from Walmart where the Paypal one click checkout can be presented above the card form or even alongside the checkout button that brings the user to this payment page.

<div align="center">
<img src='https://github.com/juspay/hyperswitch/assets/115226524/e323a5f1-b01d-4eca-a250-5174c4651cc4' width="40%" />
</div>
<div align="center"><i></i></div>

<br/><br/>

### Progressive disclosure of payment details: 

While [progressive disclosure](https://growth.design/psychology#progressive-disclosure) is usually a good idea to make your user get a feel of your product while onboarding, it does not make any sense to do that for card payments. Why would you display only the card number input field at the start? In this case it is better to display all the card input fields because that would make the UI look more like the card itself (in terms of the arrangement of the card number, expiry and CVV). Also, these pages display the card brands like they are clickable icons which is not the best way to do it.

<div align="center">
<img src='https://github.com/juspay/hyperswitch/assets/115226524/18884014-a5a9-4442-a0b7-fc8d62cfecf8' width="40%" />
</div>
<div align="center"><i></i></div>

<br/>

Here’s a much simpler way to do it (bonus points for the dropdown on expiry date):

<div align="center">
<img src='https://github.com/juspay/hyperswitch/assets/115226524/a3d4a02e-0999-4c72-bb46-e511e7b0e339' width="40%" />
</div>
<div align="center"><i></i></div>

<br/>

## Handling of user inputs

How complex can typing a few words inside an input field be? Well not that hard to be honest. But here’s how you can mess it up:
- Not having dynamic error validations before someone goes ahead with the payment. It is as simple as using the [Luhn algorithm](https://www.google.com/url?q=https://en.wikipedia.org/wiki/Luhn_algorithm&sa=D&source=editors&ust=1687272048772842&usg=AOvVaw2uPXuyLc6Xh85zATPZyjKf) to make some basic checks.
- Don’t display card numbers in a standard format
- Make it hard to search for billing / shipping addresses
- Provide the same generic error messages for all kinds of errors

<div align="center">
<img src='https://github.com/juspay/hyperswitch/assets/115226524/eb943e34-2d4e-48b3-b306-39267faeb061' width="40%" />
</div>
<div align="center"><i></i></div>

<br/>

## Copywriting on the checkout page

Here’s a question: What do you think you should enter in the highlighted field? If you guessed that it should be your debit / credit card number like a normal person, you are wrong. That input field is actually referring to some kind of a gift card number

<div align="center">
<img src='https://github.com/juspay/hyperswitch/assets/115226524/d28a7039-2153-46b9-9ce4-c8815f24fe37' width="40%" />
</div>
<div align="center"><i></i></div>

<br/>


Here’s another one: What do you think the ‘Edit’ button does? Turns out that in this case, it is a toggle for changing your payment method. Why not keep it simple and just display the available payment methods upfront?

<div align="center">
<img src='https://github.com/juspay/hyperswitch/assets/115226524/b6706bea-65e2-47d8-90c9-055165557634' width="40%" />
</div>
<div align="center"><i></i></div>

<br/>

## Navigation on the payment sheet

Some payment methods might ask for multiple inputs from the user and the number of steps involved might not be directly in your control. However this is not the case for common payment methods like cards. Here’s how you can get it wrong:

<div align="center">
<img src='https://github.com/juspay/hyperswitch/assets/115226524/4bb29652-f31a-4372-b93d-b70fedc2aa51' width="40%" />
</div>
<div align="center"><i></i></div>

<br/>

<div align="center">
<img src='https://github.com/juspay/hyperswitch/assets/115226524/2b35b1b3-5ee4-4eff-98b1-ece4e56b8b7f' width="40%" />
</div>
<div align="center"><i></i></div>

<br/>

So 2 scrolls, 4 clicks and a new page before I enter my card details? Seriously? A lengthy checkout page equals a bad payment experience. It worsens on a mobile screen where you have to scroll multiple times, just to see the payment options. Plus, I need to enter my card type (credit/ debit), then select the card network (Visa, Mastercard, etc.). Why can’t this be detected from my card number?


On clicking Continue to Payment, I’m taken to a new page where I have to enter the card details. On this new page, I have to spend additional energy and time to re-check my order details (because it’s natural to be cautious for a high value purchase) and then proceed. It would have been a better experience to enter the card details on the first page itself, where I had first checked the order details

## Keeping it simple

Maybe the worst mistake you can make is to optimize something that should not exist in the first place. You have already done a great job bringing your customer till the final checkout page. So it’s best to keep it as simple as possible. Maybe you don’t need to wrap a payment method inside multiple boxes. Maybe you just need to let it be.


<div align="center">
<img src='https://github.com/juspay/hyperswitch/assets/115226524/5589a905-22ca-49f2-9870-48242ed4d8a7' width="40%" />
</div>
<div align="center"><i></i></div>

<br/>

---
- Want to contribute? Check out some of our [good first issues here.](https://github.com/juspay/hyperswitch/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22)
- Try Hyperswitch. [Get your API keys here.](https://app.hyperswitch.io/)



