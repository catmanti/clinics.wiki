# This is about a Clinic Database
## It's Very Easy
What you should do is to do the work.

 class OrderCreateView(CreateView): 

    model = Order
    fields = ["order_date", "unit"]
    template_name = "consume/order_form.html"
    success_url = "/order/"