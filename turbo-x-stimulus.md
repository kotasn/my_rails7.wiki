posts_controller.rb
```ruby
def new
  @post = Post.new post_params
end

....
private

def post_params
  # fetchにする
  params.fetch(:post).permit(:body, :access, :passcode)
end
```

---

_form.html.erb
```html.erb
<%= form_with(model: post) do |form| %>
  <% if post.errors.any? %>
    <div style="color: red">
      <h2><%= pluralize(post.errors.count, "error") %> prohibited this post from being saved:</h2>

      <ul>
        <% post.errors.each do |error| %>
          <li><%= error.full_message %></li>
        <% end %>
      </ul>
    </div>
  <% end %>

  <div>
    <%= form.label :body, style: "display: block" %>
    <%= form.text_area :body %>
  </div>
  <!-- turboのupdate表示部分 -->
  <div id="turbo-stream-target">hello!!</div>
  <!-- [turboトリガー](data: { form_element_target: "submitbtn"}) -->
  <div data-controller="form-element">
  <!-- form_element_target はjsのファイル名_target -->
  <!-- turboトリガー -->
    <%= form.button "Validate", formaction: new_post_path, formmethod: :get, data: { turbo_frame: :passcode_field, form_element_target: "submitbtn"} %>

    <div>
      <%= form.label :access, style: "display: block" %>
  <!-- jsで作成した「remotesubmit」を指定（form-element#remotesubmit"） -->
  <!-- ↑にすることでjsでclickアクションを発火 -->
      <%= form.select :access, Post.accesses, { include_blank: true }, { data: { action: "change->form-element#remotesubmit"}} %>
    </div>
  </div>
  <!-- ここにturbo発火 -->
  <%= turbo_frame_tag :passcode_field do %>
    <%= post.passcode_protected? %>
    <% if post.passcode_protected? %>
  <!-- turbo update トリガー -->
      <%= turbo_stream.update "turbo-stream-target", html: Time.zone.now%>
    <div>
      <%= form.label :passcode, style: "display: block" %>
      <%= form.text_field :passcode %>
    </div>
    <% end %>
  <% end %>

  <div>
    <%= form.submit %>
  </div>
<% end %>
```

---

form_element_controller.js

```javascript
import { Controller } from "@hotwired/stimulus"

// Connects to data-controller="form-element"
export default class extends Controller {
  static targets = ["submitbtn"]
  connect() {
    this.submitbtnTarget.hidden = true
  }
  // click動作
  remotesubmit() {
    this.submitbtnTarget.click()
  }
}
```
