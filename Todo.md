#TODO

- [x] language menu
- [x] logs and hit counter
- [x] forgot password
- [x] reset password
- [x] form select, checkbox and radio button
- [x] form readonly, disabled visibilities
- [x] API
- [ ] On signin status deactivated message
  - form->database->signin()

Support
- Extension
    - [x] verso
    - [x] environment

    - [x] validation
    - [x] mail
    - [x] authorization
    - [x] form
    - [ ] database
    - [ ] configuration

## [Database](Queries)
- Available
    - [x] MySQLi
    - [ ] MySQLite

- Connection
    - [x] MySQLi
    - [ ] MySQLite
    - [ ] PDO

- Extendable
    - [x] Basic
    - [ ] Table
    - [ ] Index
    - [ ] Validate

- Query
    - [x] `query()`
    - [x] `insert()`
    - [x] `select()`
    - [x] `update()`
    - [x] `delete()`

- Callable :wavy_dash:
    - [x] `rowsCalc()`
    - [x] `from()`
    - [x] `to()`
    - [x] `where()`
        - [x] Features (OR,AND) (Array, String)
        - [x] Improved
    - [x] `group_by()`
    - [x] `order_by()`
    - [x] `limit()`
    - [x] `offset()`
    - [x] `build()`
    - [x] `execute()`

- Builder
    - [x] `build_select()`
    - [x] `build_set()`
    - [x] `build_values()`
    - [x] `build_columns()`
    - [x] `build_from()`
    - [x] `build_where()`
        - [x] Speed
        - [x] Improved
    - [x] `build_where_implode()`
    - [x] `build_where_operator()`
    - [x] `build_where_addslashes()`
    - [ ] `build_insert_into()`
    - [ ] `build_update()`
    - [ ] `build_group_by()`
    - [ ] `build_order_by_build()`
    - [ ] `build_limit()`
    - [ ] `build_offset()`
    - [x] `build_insert()`
    - [x] `build_update()`
    - [x] `build_delete()`

## [Form](Form)
`Form::name()->setting()->response()`
- Name :wavy_dash:
- Setting :wavy_dash:
    - [x] `->basic`
    - [ ] `->advanced`
- Response :wavy_dash:
    - [x] `->response()`
    - [x] `->insert()`
    - [ ] `->select()`
    - [x] `->update()`
    - [ ] `->delete()`
    - [x] `->signin()`
    - [x] `->signup()`
    - [x] `->signout()`
    - [ ] `->profile()`


## Language
`$this->language()`
- Method :wavy_dash:
    - [x] `->lang()`
    - [ ] `->lang_menu()`
- Initiation
    - [ ] Manager need to be improved

## [Template](Template)
`$this->template()`
- Method :wavy_dash:
    - [x] `->template()`

## [Html](Html)
`$this->html()`
- Method :wavy_dash:
    - [x] `->html()`
        - available in both `Request\Html` and `$this->html()`
    - [ ] `new html(tag:string, text:string, attr:array)`

## [Menu](Menu)
`$this->menu()`
- Method
    - [x] `->menu()`
        - Child active needs to improve..
        - wrapping

## Authorization
`$this->authorization()`
- Method :wavy_dash:
    - [x] `->authorization()`
        - but need to improved

## :dizzy: $this
  - [x] = __construct
  - [ ] => home
  - [x] => __set
  - [x] => __get
  - [x] => __call
  - [ ] => configuration
  - [ ] => content
  - [ ] => language
  - [ ] => array_sentence
  - [ ] => array_key_join_value
  - [ ] => error_get_last
  - [ ] => template

## :dizzy: Service
- [x] => Config
- [x] => Cookie
- [x] => Database
- [x] => Template
- [x] => Language
- [ ] => Form
- [x] => Html
- [x] => Navigation
- [x] => Timer
- [x] => Validate

## :dizzy: Core!
- [ ] Application is live or deploy!
- [x] extending Environment
- [ ] add verso->page wiki
- [x] trait Initiate
    - `self::$CoreVar` -> moved to `Application::` and object
- [x] message for invalid database connection
- [ ] None Class/Method exists
    - error message (disable InitiateError on live application)
