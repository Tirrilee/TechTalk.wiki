# 잡다한 Javascript 지식

Html과 마찬가지로 글을 한개 쓰기는 애매하지만, 정리해 두면 좋을 내용을 정리할 것입니다.
이것도 순전히 저의 메모 용도이지만, 읽고 적용해 구현이 쉬워진다면 더할나위 없이 좋을 것 같습니다! :)

### JQuery를 사용하는 또 다른 방법!

코드를 분석하다보니 JQuery를 효율적으로 사용하는 다양한 방법을 만날 수 있었는 데 그 중에 하나를 메모해보려고 합니다!

```cs
@using (Html.BeginForm("", "", FormMethod.Post, new { id = "FormId", enctype = "multipart/form-data" })) {}
```
위에는 Razor 문법입니다. Razor 문법에 대해서는 따로 검색을 해보시길 바랍니다.
```html
<form></form>
```
태그와 같은 기능을 합니다. Post형식으로 보내고 있으며 저 문법 아래에는 다양한 Input과 TextBox가 있습니다.

이를 처리하려고 할때 저는 객체를 만들어서 JQuery로 보내고 Back단에서 처리한 데이터를 가지고 오고 싶었습니다.
다양한 방법으로 가져올 수 있지만 이 방법도 좋은 방법이라고 생각하여 메모해둡니다!

#### Javascript
```js
function fnInsertGeneralPartner() {
       var $objForm = $("#FormId");
       var $objFormData = new FormData($objForm);

       $objFormData.append("strName", $("#txtName").val());
       $objFormData.append("intFlag", $objSelector.find("#Flag").prop("checked") ? "1" : "2");

       if ($objSelector.find("#file").val() != "") {
           $objFormData.append("file", $objSelector.find("#file")[0].files[0]);
       };

       var ins = document.getElementById('subfile').files.length;
       for (var i = 0; i < ins; i++) {
           $objFormData.append("subfile", document.getElementById('subfile').files[i]);
       }

       var strCallUrl   = "@Url.Action("URI", "Controller Name")";
       var strCallBack = function (objJson) {
           if (objJson.ErrCode == 0) {
               document.location.href = "Success URI";
           } else {
               document.location.href = "Fail URI";
           }
           return;
       };
       BOQ.Ajax.jQuery.fnRequestFile($objFormData, strCallUrl, strCallBack);

       return;
   }
```
아까 Html.BeginForm에서 입력한 id 값을 이용합니다.
Id 값으로 Form을 가져오고 FormData를 이용해 그 Form에 있는 데이터에 접근할 수 있도록 만듭니다.
.append 함수를 이용해 이름과 value 값을 설정하고, 이 값을 ajax로 보냅니다.

ajax로 보내는 방법도 효율적이라고 생각했는데, CallUrl과 CallBack을 이용해서 원하는 결과값을 Customizing 한 이후에 보냅줍니다. 이렇게 구현한다면 각 결과마다 Ajax를 만드는 것이 아닌, 한개의 Ajax를 만들어서 parameter 값만 변경시켜주면 다양한 기능을 할 수 있게 됩니다.

#### JQuery
```js
BOQ.Security = {
    getVerificationToken: function() {
        var strCSRFValue = "";
        strCSRFValue = $("input[name='" + BOQ.CSRFID + "']").val()
        return strCSRFValue;
    }
}

BOQ.Ajax = {
  fnRequestFile: function (requestData, strCallUrl, strCallBack, isaSync) {
            $.ajax({
                cache: false,
                async: (typeof (isaSync) == "undefined" ? true : BOQ.Utils.fnGetBoolean(isaSync)),
                type: "POST",
                data: requestData,
                url: strCallUrl,
                contentType: false,
                processData: false,
                headers: { "__RequestVerificationToken": BOQ.Security.getVerificationToken() },
                beforeSend: function () {
                    if (arrParameter.ISLOADING == undefined) {
                        BOQ.Ajax.fnAjaxBlock();
                    }
                },
                complete: function () {
                    if (arrParameter.ISLOADING == undefined) {
                        $.unblockUI();
                    }
                },
                success: function (objJson) {
                    try {
                        if (typeof (objJson) === "object") {
                            eval(strCallBack)(objJson);
                        } else if (typeof (objJson) === "string") {
                            eval(strCallBack)(jQuery.parseJSON(objJson));
                        } else {
                            if (intErrCnt == 3) {
                                alert(BOQ.COMMONERRORMSG);
                            }
                        }
                    } catch (ex) {
                        alert(ex.message);
                    }
                },
                error: function (XMLHttpRequest, textStatus, errorThrown) {
                    if (XMLHttpRequest.readyState == 4 && textStatus == "parsererror") {
                        alert(BOQ.COMMONERRORMSG);
                    } else if (XMLHttpRequest.readyState == 0 && textStatus == "error") {
                        alert(BOQ.COMMONERRORMSG);
                    }
                }
            });
        }
    }
  }
```

Ajax를 처리하는 부분입니다. 길어보이지만 차근 차근 뜯어보면 어려운 기능은 없습니다.
일단 원래 Ajax 처럼 POST를 처리하는 것입니다. 이 코드에서는 AntiCSRF로 인해 (관련 내용은 [WebSite 기능 구현 로직 분석](https://github.com/Tirrilee/TechTalk/wiki/WebSite-%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84-%EB%A1%9C%EC%A7%81-%EB%B6%84%EC%84%9D)을 참고하시면 됩니다! :)) Token을 함께 보내고 있습니다.

중요한건 받아오는 부분이라고 생각합니다.
참고로 가져오기 전에 Block은 CSS를 변경하여 화면에 약간 반투명 검은색 처럼 지금 데이터 로딩 중이니 사용할 수 없다. 정도를 나타내도록 변경시키는 것입니다.
성공시 unblock은 당연히 원 상태로 돌려놓는 것입니다.

Success 시에는 CallUrl과 CallBack을 사용합니다.
함수를 사용하는 방법을 보면
```js
eval(strCallBack)(objJson)
```
을 이용하여 strCallBack을 실행하고 그 parameter로 objJson을 넣고 있습니다!!
그냥 이게 신기했어요..

암튼 에러 처리도 너무 깔끔하게 잘 되어있는 코드같아서 참고 및 메모용으로 적어놓았습니다!! :)
