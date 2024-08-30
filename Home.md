Welcome to the ppx wiki!

`ppxlib`'s Transition
------------

We are following a multi-step plan to keep the PPX ecosystem up-to-date without coordinating with the compiler devs. You can find that plan's contents and its current status on [our wiki page about it](https://github.com/ocaml-ppx/ppxlib/wiki/The-State-of-the-PPX-Transition).
 
Furthermore, there are some discuss.ocaml.org posts about the transition reflecting the situation at the time they were written:
- In October 2023, @pitag-ha [gave a historic summary when giving space for feedback and objections to the community wrt the deprecation of ocaml-migrate-parsetree](https://discuss.ocaml.org/t/deprecating-ocaml-migrate-parsetree-in-favor-of-ppxlib-also-as-a-platform-tool/13240)
- In July 2021, @pitag-ha [summarized the transition in detail and give an update on its state](https://discuss.ocaml.org/t/an-update-on-the-state-of-the-ppx-ecosystem-and-ppxlib-s-transition/8200)
- In February 2021, @NathanReb [announced the release of the `ppxlib` version containing the AST bump to `4.12` and explained our workflow of sending patch PRs to PPXs we'd break](https://discuss.ocaml.org/t/ppxlib-0-22-an-update-on-the-state-of-ppx/7296)
- In August 2020, @jeremiedimino [announced the upcoming `OMP2` release and pointed out what the next steps would be](https://discuss.ocaml.org/t/ppx-omp-2-0-0-and-next-steps/6231)
- In June 2020, @jeremiedimino [explained how `OMP2` would look like and what the `OMP` major release would imply](https://discuss.ocaml.org/t/ocaml-migrate-parsetree-2-0-0/5991)


Dev meetings
------------

We have frequent developer meetings. Since the beginning of 2023, they are monthly, every third Tuesday of the month at 6 pm CET. Everyone is welcome to join:
- Video call link: https://meet.google.com/yxw-ejnu-cju
- To remember, you can [add the monthly event to your Google calendar](https://calendar.google.com/calendar/event?action=TEMPLATE&tmeid=Y2gyYmZpcWt0cWI2dGgzNGFqczhxZWhyZHBfMjAyMzA2MjBUMTYwMDAwWiBjXzlhMWJiOWVlYmQzNjM5YTJkYjgyNjhjMzZhMjZkZjViMmQ4N2VmY2JhZjM5YTJjMGEyZDE0YzlhY2JkMTJlNmZAZw&tmsrc=c_9a1bb9eebd3639a2db8268c36a26df5b2d87efcbaf39a2c0a2d14c9acbd12e6f%40group.calendar.google.com&scp=ALL)

Here're the meeting notes of past meetings:
- [20/08/2024](https://github.com/ocaml-ppx/ppxlib/wiki/dev-meeting-2024-08-20)
- [23/07/2024](https://github.com/ocaml-ppx/ppxlib/wiki/Dev-Meeting-2024-07-23)
- [18/06/2024](https://github.com/ocaml-ppx/ppxlib/wiki/Dev-Meeting-2024-06-18)
- [28/05/2024](https://github.com/ocaml-ppx/ppxlib/wiki/Dev-Meeting-2024-05-28)
- [16/04/2024](https://github.com/ocaml-ppx/ppxlib/wiki/Dev-Meeting-2024-04-16)
- [22/03/2024](Dev-meeting-22-03-2024)
- [19/02/2024](Dev-meeting-19-02-2024)
- [16/01/2024](Dev-meeting-16-01-2024)
- [19/12/2023](Dev-meeting-19-12-2023)
- [21/11/2023](Dev-meeting-21-11-2023)
- [17/10/2023](Dev-meeting-19-09-2023)
- [19/09/2023](Dev-meeting-19-09-2023)
- [18/07/2023](Dev-meeting-18-07-2023)
- [22/06/2023](Dev-meeting-22-06-2023)
- [16/05/2023](Dev-meeting-16-05-2023)
- [19/04/2023](Dev-meeting-19-04-2023)
- [23/02/2022](dev-meeting-20220223)
- [09/02/2022](dev-meeting-20220209)
- [26/01/2022](dev-meeting-20220126)
- [06/05/2021](dev-meeting-20210506)
- [22/04/2021](dev-meeting-20210422)
- [01/04/2021](dev-meeting-20210402)
- [18/03/2021](dev-meeting-20210318)
- [11/03/2021](dev-meeting-20210311)
- [04/03/2021](dev-meeting-20210304)
- [25/02/2021](dev-meeting-20210225)
- [18/02/2021](dev-meeting-20210218)
- [11/02/2021](dev-meeting-20210211)
- [04/02/2021](dev-meeting-20210204)
- [28/01/2021](dev-meeting-20210128)
- [21/01/2021](dev-meeting-20210121)
- [07/01/2021](dev-meeting-20210107)
- [17/12/2020](dev-meeting-20201217)
- [26/11/2020](dev-meeting-20201126)
- [19/11/2020](dev-meeting-20201119)
- [05/11/2020](dev-meeting-20201105)
- [30/10/2020](dev-meeting-20201030)
- [22/10/2020](dev-meeting-20201022)
- [15/10/2020](dev-meeting-20201015)
- [08/10/2020](dev-meeting-20201008)
- [30/09/2020](dev-meeting-20200930)
- [24/09/2020](dev-meeting-20200924)
- [17/09/2020](dev-meeting-20200917)
- [10/09/2020](dev-meeting-20200910)
- [03/09/2020](dev-meeting-20200903)
- [20/08/2020](dev-meeting-20200820)
- [06/08/2020](dev-meeting-20200806)
- [30/07/2020](dev-meeting-20200730)
- [23/07/2020](dev-meeting-20200723)
- [16/07/2020](dev-meeting-20200716)
- [09/07/2020](dev-meeting-20200709)
- [02/07/2020](dev-meeting-20200702)
- [25/06/2020](dev-meeting-20200625)
- [12/06/2020](dev-meeting-20200612)
- [04/06/2020](dev-meeting-20200604)
- [14/05/2020](dev-meeting-20200514)
- [07/05/2020](dev-meeting-20200507)
- [30/04/2020](dev-meeting-20200430)
