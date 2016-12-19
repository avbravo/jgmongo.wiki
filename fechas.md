 <div class="form-group row">

                                <p:outputLabel class="col-xs-2 col-form-label" value="#{msg.fecha}"/>
                                <div class="col-xs-4">

                                   <p:calendar id="desde"  class="fullWidth required"
                                                selectOtherMonths="true"
                                                navigator="true"
                                            
                                        pattern="dd/MM/yyyy HH:mm"
                                                value="#{tipovehiculoController.tipovehiculo.fecha}" title="#{msg.fecha}" >

                                    </p:calendar>
                                </div>
                              
                            </div>




En un datatable
  <p:column headerText="#{msg.fecha}" filterBy="#{item.fecha}" sortBy="#{item.fecha}" >
                                    <h:outputText value="#{item.fecha}" >

                                        <f:convertDateTime pattern="dd/MM/yyyy HH:mm a" />
                                    </h:outputText>
                                </p:column>



