# Template Post Form
<details>
<summary>層級關係：</summary>
<pre>
{
  // id ,confirm , pageMap 必須要存在此層級
  id: -1,
  confirm: false,
  pageMap:{
    //此層級為分頁（subPage）並且key需從 1 開始（key >= 0）
    1:{
      //此層級為區域分區key可從0開始
      0:{
        //此層級為物件層下方物件欄見各種物件
      },
      .
      .
      .
    },
    2:{},
    .
    .
    .
  }
}
</pre>
</details>

<details>

<summary>原子物件</summary>
<h4> 類型(type)務必相對應！否則一律以input(預設值)顯示</h4>
<h4> * 代表可不輸入 ， # 為預設值</h4>

| 變數    | 注解                                 |
|---------|--------------------------------------|
| value   | 值                                   |
| keyName | 代號                                 |
| type    | 類型                                 |
| wording | 標題                                 |
| options | 選項                                 |
| remark  | 下方會出現的備註（固定為紅色不可改） |
| color   | 字體顔色                             |
| align   | 對齊 e.g.（left,right,center)        |
| size    | 字體大小                             |
| display | 是否顯示標簽                         |
|         |                                      |
|         |                                      |
|         |                                      |
|         |                                      |
|         |                                      |

標籤
<pre>
{
  value: '', 
  type: 'label', 
  * color: '', # rgba(0, 0, 0, 0.54)
  * align: '', # center
  * size: '',  # 15px
  * display:'' # flex
}
</pre>

選項按鈕
<pre>
{
  value: '',
  keyName: '',
  type: 'select', 
  wording: '',
  options: [],
  remark: '',
}
</pre>

textArea 輸入
<pre>

{
  value: '',
  keyName: '',
  type: 'textarea',
  wording: '',
  elementAttrs: {
  * style: {
      //css code here
    }
}
</pre>
</details>
       
      