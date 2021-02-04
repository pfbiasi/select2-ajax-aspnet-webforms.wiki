Welcome to the select2-ajax-aspnet-webforms wiki!

Select2 library is a great option for modern UIX, however using it with ajax feature in aspnet C# webforms maybe a little bit frustrade once you want handle dropdownlist selected change events like webforms normalys do. This article is intend to help with a specific approach how manage selected itens on c# code behind for select2 ajax in webforms.

### # Getting start with Ajax (remote data)
https://select2.org/data-sources/ajax

This article does not intend to tell you how select2 ajax works itself neither how setting this up once you can learn this on the right above link, so I am going to move to the real problem.

# COMMOM ISSUE WITH SELECT2
If you change the url from the given example you may end up in a commom issue where after load all options on the dropdown list you cannot click on it and select an option, you may be sure you are returning a property called `id` otherwise select2 will not set the attribute aria-selected.

more here:https://github.com/select2/select2/issues/3238#issuecomment-90298289
and here: https://select2.github.io/announcements-4.0.html#changed-id

***

After implementing select2 ajax in your aspnet c# project you may want (of course) get the selected values from the control. We used to do that in different ways like:

1. Using OnSelectedIndexChanged method. That tells us on the code behind that after every single element index change occurs then you can get that particular selected value (or item) on the code behind.

`<asp:DropDownList ID="dd" runat="server" OnSelectedIndexChanged="dd_SelectedIndexChanged"></asp:DropDownList>`

2. Using code behind after a button click event (for instance) to get the selected value (or item).

The problem here is that for select2 ajax the default property that use to have the selected value is null.

In order to work around this issue, a small jquery set of logics can help you to get those select values.

## Solving the problem

1. Create a new control where you can store the select values everytime a item is selected on select2 dropdown list:

`<asp:TextBox ID="tbSelectIds" runat="server" style="display:none"></asp:TextBox>`

Here you can use any type of control like hidden fields e etc.

2. Base on the provided example how setting up select2 ajax, you may have a javascript method called `formatRepoSelection` which will be called after an item being clicked to be selected, this is the firts step we need change.

This method will be probably something like:

		function formatRepoSelection(repo)
		{
                     return repo.full_name || repo.text;
            }

You need change it to store the selected value on the new control created on the step 1 right above:

		function formatRepoSelection(repo)
		{
			var newId = '{ "id":"' + repo.id + '"},';

			var ids = $("#<%=tbSelectIds.ClientID %>").val();

			if (~ids.indexOf(newId) == 0) {
                            $("#<%=tbSelectIds.ClientID%>").val(ids + newId);
                   }
                   return repo.full_name || repo.text;
		}

3. You also may need update those selected itens when a previous selected item is deleted from the select2 control. To do that, we need override the method available in select2 called `unselect`:

        $('.js-data-recipients').on('select2:unselect', function (e) {
            var data = e.params.data;

            var oldId = '{ "id":"' + data.id + '"},';

            var ids = $("#<%=tbSelectIds.ClientID %>").val();

			if (~ids.indexOf(oldId) < 0)
			{
                ids = ids.replace(oldId, '');
				$("#<%=tbSelectIds.ClientID%>").val(ids);
			}
		});

4. Now when you hit a button (for instance) you'll have the control `tbSelectIds` filled up with the selected itens in a json format.

You can easily convert it to an list of object:

        public class SelectedItens
        {
            public string id { get; set; }
        }

        protected void lnkSend_Click(object sender, EventArgs e)
        {
            var json = "[ " + tbSelectIds.Text + "]";

            var listOfObject = Newtonsoft.Json.JsonConvert.DeserializeObject<List<SelectedItens>>(json);
        }



***
# PENDING CODE> AVAILABLE SOON