Welcome to the AppArchitectures wiki!
Основная цель любой архитектуры приложения -- отделить юзер интерфейс от бизнес логики.
MVVM 
||||
View - содержить вью компоненты и логику касающуюся layout элементов, анимации, инициализации UI -  компонентов. View  observing изменения со стороны пользователя и observing ViewModel на наличие новых данных, которые он может ей предоставить

ViewModel - прослойка между View и Model, предоставляет набор пользовательских интерфейсов, каждый из которых представляет соответствующий VIew. Таким образом вся работа с View происходит через ViewModel, таким образом вся логику по преобразованию и работе с данными с model скрывается от View во ViewModel
ViewModel - обрабатывает пользовательские действия с View, работает с данными из model, служит адаптером для View и Model
ТАким образом ViewModel предоставляет интерфейсы для View и реализует ту логику, которая не вынесенна в DI - компоненты
ViewModel энкапсулирует в себе контроллер и презентор

Controller - Координирует взаимодействие View между собой. Управляет жизненным циклом MVVM - модуля

/ Базисную логику coordinator`a можно описать:











MVC
Основные проблемы MVC
-Large MVC
-View states and how to do with them
-Observation
 



protocol CoordinatorProtocol {
    
    // Разворачивание координатора
    func start(from viewController: UIViewController) -> Observable<Void>
    
    // Переход к другому координатору
    func coordinate(to coordinator: CoordinatorProtocol, from viewController: UIViewController) -> Observable<Void>
}

import Foundation
import RxSwift
import UIKit

class AppCoordinator: CoordinatorProtocol {
    
    // MARK: Public Properties
    
    lazy var loginCoordinator = LoginCoordinator()
    
    // MARK: Private Properties
    
    private let disposeBag = DisposeBag()
    
    // MARK: CoordinatorProtocol Methods
    
    func start(from viewController: UIViewController) -> Observable<Void> {
        viewController.rx.viewDidAppear.bind(onNext: { [unowned self] () in
            self.coordinate(to: self.loginCoordinator, from: viewController)
        }).disposed(by: disposeBag)
        
        return Observable.never()
    }
    
    func coordinate(to coordinator: CoordinatorProtocol, from viewController: UIViewController) -> Observable<Void> {
        return coordinator.start(from: viewController)
}

Как правило в координаторе происходит инициализация VC и связывание ее с 
Таким образом можно сказать что координатор оборачивает связку V - VM

Coordinator -- взаимодествие с V-VM при переходах и в случае, если экрна состоит из нескольких таких связных модулей




//      Clean Arhitecture


//Domain Layer -- Use Cases, Entities
//Presentation Layer -- View Modules
//Data Repositories

 //Зависимости в Clean Arhitecture
//Domain Layer <- Presentation Layer
//Domain Layer <- Data Repositories

//Domain Layer в теории самый независимый, предпологает наилучшую тестабилити и переносимость
//Presentation Layer содержит view  и какую-то реализацию presenters. В презенторе выполняются юс.- кейсы
//Data rep. содержит repository coordinator, сами репоситории (local или network API), также содержит mapping network response(как правило JSON) в объекты --- t.e. Decodable/Encodable to domain

//
//    Data Flow
//    1. UI calls method from ViewModel (Presenter).
//    2. ViewModel executes Use case.
//    3. Use case combines data from User and Repositories.
//    4. Each Repository returns data from a Remote Data (Network), Persistent DB Storage Source or In-memory Data (Remote or Cached).
//    5. Information flows back to the UI where we display the list of items.



// Основное назначение DI -- мокать di - контайнеры
