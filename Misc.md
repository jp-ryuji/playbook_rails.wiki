- [rubylar](http://rubular.com/) - a Ruby regular expression editor
- [APM tools (ja)](https://boxil.jp/mag/a3041/)
  - [SKYLIGHT](https://www.skylight.io/)

- [Ruby Rogues](https://devchat.tv/ruby-rogues/)

- Reference Implementation
  - [Operation class at Trailblazer](https://github.com/trailblazer/trailblazer/tree/master/lib/trailblazer/operation)

- Recommended Books
  - [Domain-Driven Design by Eric Evans](https://www.amazon.co.jp/dp/B00794TAUG)
  - [エリック・エヴァンスのドメイン駆動設計](https://www.amazon.co.jp/dp/B00GRKD6XU)

- [「悪い方が良い」原則](https://note.mu/ruiu/n/n9948f0cc3ed3)

- [TechRacho](https://techracho.bpsinc.jp/)

- [Monitoring（サービス生死監視）](https://made.livesense.co.jp/entry/2017/08/16/080000)
  - Status Cake, Uptime Robot など

- [Awesome Graphql](https://github.com/chentsulin/awesome-graphql)

- SimpleDelegatorでDecoratorを作る
参考: https://webuilder240.hatenablog.com/entry/2018/11/09/231436
```ruby
# app/presenters/dashboard/sidebar_link_presenter.rb
module Dashboard
  class SidebarLinkPresenter < SimpleDelegator
    attr_reader :title, :url, :i_class, :options

    def initialize(view, title:, url:, i_class: nil)
      super(view)
      @title = title
      @url = url
      @i_class = i_class
      @options = options
    end

    def call
      content_tag(:li) do
        active_link_to(url, class: "b-dashboardSidebar__link", active: :exact, class_active: "is-current") do
          concat(content_tag(:i, nil, class: i_class))
          concat(title)
        end
      end
    end
  end
end
```
```ruby
# app/views/layouts/_dashboard_sidebar.html.erb
<aside class="b-dashboardSidebar">
  <nav>
    <ul>
      <%= Dashboard::SidebarLinkPresenter.new(self, title: t('other.header.work'), url: "/dashboard/works", i_class: "i-dashboardWorks").call %>
    </ul>
  </nav>
</aside>
```