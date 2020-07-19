# 名護へGOでのプロジェクト運営方針

名護へGOでは、2週間単位での反復開発を行う。<br>
週1回の定例会議にてissuesの進捗、課題の整理を実施する。<br>
<br>
以下にissuesの運用について示す。<br>

[名護へGOプロジェクト](https://github.com/yoshitokamizato/go-to-nago/projects/2)

## New Issues

メンバーが課題を発見しissueを作成したら、New Issuesに登録する。<br>
定例会議でissueに優先度をつけ、Iceboxもしくはbacklogに全て移動する。<br>
緊急度の高いものは適宜対応する。<br>

## Icebox

優先度が低いissue はIceboxに移動する。<br>
定例会議で優先度の見直しがを行い、優先度が高くなったものはbacklogに全て移動する。<br>
メンバーがbacklogのissueに集中できるようにするために設置する。<br>

## Backlog

優先度が高い issue は backlogに移動する。<br>
定例会議では2週に1度の反復で担当をアサインしbacklogに追加し、反復の中で全てのissueを達成する。<br>

## In Progress

実際にアサインされたメンバーが着手したら issue を In Progress に移動する。<br>
アサインされた担当者（この issue を完了にする責任を負う）が設定される。<br>
進捗によりメンバー間でアサインを入れ替えることを適宜実施する。<br>

## In Review

担当者がタスクをこなしたら、issue を In Reviewに移動しレビューを実施する。<br>
レビューとは他のメンバーによる検証や評価、ステージング環境での総合テストを指す。<br>
定例会議ではIn Reviewに残っているものはレビュー漏れしているものなので空にするように確認する。<br>

## Done

issueを完全に完了したら、Doneに移動する。<br>
isusueには完了の定義をする。<br>
基本的にはDoneに移動したissueはクローズしているが、完了したがまだデプロイはしていないなどの必要な指標を達成していない場合はクローズせずに残しておく。<br>
